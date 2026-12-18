# Seerr Notifications

Moonbase can tell people what is happening with their Seerr requests and issues, right inside the Moonfin apps instead of over email or Discord. Someone submits a request, an admin approves it, the movie lands in the library, and the people who care about that event hear about it.

The same notifications also cover new media, finished recordings, calendar reminders, watch parties and a child asking to leave Kids Mode. Those don't need Seerr, and [User preferences](#user-preferences) and [Admin choices](#admin-choices) below cover them too.

## What you need

- Moonbase on Jellyfin, Emby or Plex, with Seerr enabled and its URL set in the admin panel. Plex needs Moonbase 3.2 or newer.
- Each user signed in to Seerr at least once through a Moonfin client, so the server holds a session for them. A user with no session can't be targeted.
- A server address Seerr can actually reach, since Seerr is the one calling your server. A plain LAN address like `http://192.168.1.10:8096` works fine, no proxy needed.
- If you run behind a reverse proxy, it has to forward every `/Moonfin/` path, including `/Moonfin/Seerr/Webhook`. See [Reverse Proxy and Seerr](Reverse-Proxy-and-Seerr).

Nothing extra is needed for phone notifications. Push works out of the box through the hosted relay.

## How it works

Seerr fires a webhook at your server whenever something notable happens. Moonbase reads it, works out which users should hear about it, checks their preferences and Seerr permissions, and delivers on two paths at once:

1. **The live stream.** Any client that's open and connected gets the notification immediately and draws it on screen.
2. **Push.** For phones and tablets, the same notification also goes out over Firebase Cloud Messaging, so a backgrounded or fully closed app still shows it through the operating system.

Both paths are gated by the same per-user preferences, so turning something off turns it off everywhere. Duplicates are suppressed for a minute, so a burst of webhook traffic for one title doesn't become a stack of identical notifications. When Seerr, New Media and a calendar reminder all announce the same title within 15 minutes, only the first one goes out.

## Which events turn into notifications

| Seerr event | Shows as | Goes to |
| --- | --- | --- |
| `MEDIA_PENDING` | New request | Everyone signed in to Seerr through Moonfin who can manage requests (Manage Requests, Admin, or the Seerr owner), apart from the requester and anyone who turned it off |
| `MEDIA_AUTO_APPROVED` | Request auto-approved | The same people as a new request |
| `MEDIA_FAILED` | Request failed | The same people as a new request, when Seerr couldn't send it to Radarr or Sonarr |
| `MEDIA_APPROVED` | Request approved | The requester |
| `MEDIA_DECLINED` | Request declined | The requester |
| `MEDIA_AVAILABLE` | Now available | The requester, with the season number when it's a partial series request |
| `ISSUE_CREATED` | New issue | Everyone who can manage issues in Seerr, apart from the reporter |
| `ISSUE_COMMENT` | Issue comment | The other side of the thread. Nobody is notified about their own comment |
| `ISSUE_RESOLVED` | Issue resolved | The reporter, unless they resolved it themselves |
| `ISSUE_REOPENED` | Issue reopened | The reporter, unless they reopened it themselves |

Permissions come from Seerr, not from your media server. Manage Requests, Manage Issues, Admin, and the Seerr owner account are what make someone a manager.

Tapping a notification takes you somewhere useful. Request events open the Seerr detail page for that title, an availability notification opens the item in your library, and issue events open the Issues tab on the requests screen.

## Server setup

Moonbase registers its own webhook in Seerr for you. Once an admin has signed in to Seerr through Moonfin, the plugin writes the webhook URL, secret, payload template, and event list into Seerr's webhook agent. It only writes when something is actually different.

**The one setting that trips people up is Public Server URL.** Seerr has to reach your server, and the server can only guess its own address. If Seerr and your server live in separate containers or on separate hosts, set **Public Server URL** under Web Client > Connecting to this server in the Moonbase admin panel to a base URL Seerr can hit, for example `http://192.168.1.10:8096` or `https://jellyfin.example.com`. It used to sit under Seerr Integration.

The Seerr Integration section on the Integrations tab shows the current provisioning status, along with a **Re-provision webhook** button that writes the webhook again immediately. Use it after you change the public URL.

<details>
<summary><b>Advanced:</b> the foreign webhook guardrail</summary>

If Seerr already has a different webhook configured, Moonbase leaves it alone and reports that it found a foreign webhook, because Seerr only has one webhook agent slot and quietly overwriting somebody's existing integration would be rude. In that case, set Moonfin's webhook up by hand, or move the other integration elsewhere.

</details>

<details>
<summary><b>Advanced:</b> how the server guesses its address</summary>

Moonbase tries the admin override first, then your published server URL, then a LAN address, and only falls back to a loopback address as a last resort. Loopback is useless to a Seerr running in another container, so if that fallback is what got used, the admin panel flags it.

Admins can also read the details straight from the API:

```
GET /Moonfin/Notifications/WebhookInfo
POST /Moonfin/Notifications/Reprovision
```

`WebhookInfo` returns the full webhook URL including its secret, the header name if you would rather send the secret that way, the list of event types Moonfin wants, the last provisioning status, whether the resolved URL looks unreachable, and the event bitmask Seerr currently has stored.

</details>

<details>
<summary><b>Advanced:</b> setting the webhook up by hand</summary>

If auto registration can't run, open Seerr's Settings > Notifications > Webhook and fill it in yourself:

- **Webhook URL**: the URL from `WebhookInfo`, which is your public base URL plus `/Moonfin/Seerr/Webhook?secret=...`. The secret can travel as the `X-Moonfin-Webhook-Secret` header instead if you prefer to keep it out of the query string. Requests without a valid secret are rejected.
- **Notification types**: Request Pending, Request Automatically Approved, Request Approved, Request Declined, Request Available, Request Processing Failed, Issue Reported, Issue Comment, Issue Resolved, and Issue Reopened.
- **JSON payload**: Moonbase reads specific keys, so use the same template it writes automatically:

```json
{
    "notification_type": "{{notification_type}}",
    "subject": "{{subject}}",
    "message": "{{message}}",
    "notifyuser_username": "{{notifyuser_username}}",
    "{{media}}": {
        "media_type": "{{media_type}}",
        "tmdbId": "{{media_tmdbid}}",
        "tvdbId": "{{media_tvdbid}}",
        "status": "{{media_status}}"
    },
    "{{request}}": {
        "request_id": "{{request_id}}",
        "requestedBy_username": "{{requestedBy_username}}",
        "requestedBy_jellyfinUserId": "{{requestedBy_jellyfinUserId}}"
    },
    "{{issue}}": {
        "issue_id": "{{issue_id}}",
        "issue_type": "{{issue_type}}",
        "issue_status": "{{issue_status}}",
        "reportedBy_username": "{{reportedBy_username}}"
    },
    "{{comment}}": {
        "comment_message": "{{comment_message}}",
        "commentedBy_username": "{{commentedBy_username}}"
    },
    "{{extra}}": []
}
```

`requestedBy_jellyfinUserId` is the one that matters most. It lets Moonbase target the requester directly instead of guessing from a username, so drop it and availability notifications get less reliable.

</details>

<details>
<summary><b>Advanced:</b> push delivery and self-hosting</summary>

Push is what gets a notification onto a phone whose Moonfin app is closed. Everything else already works over the live stream.

By default Moonbase sends through the hosted Moonfin relay, so there is nothing to configure. The fields under **Push Delivery** on the Notifications tab are all optional:

- **Send push notifications through the hosted Moonfin relay**: on by default. With it off, nothing goes through the relay, so push only works with a service account below. The Ping answer's `pushSupported` follows it, and the apps don't set up push on a server that can't send one.
- **Push Relay URL**: leave the default unless you run your own relay.
- **Push Relay Key**: leave blank unless you were given a key of your own.
- **Push Service Account** and **Push Service Account File Path**: paste or point at a Firebase service account JSON to send directly through your own Firebase project instead of the relay. Generate it in the Firebase console under Project Settings > Service accounts. A configured service account takes priority over the relay, and the file path takes priority over pasted JSON.

**Send a test push** sends one to the phones you use Moonfin on yourself, with the saved settings. Moonfin's [privacy policy](https://moonfin.io/privacy) covers the apps and Moonbase.

Devices register their push token with the server when they sign in, and the token is dropped again on sign-out. Tokens Firebase reports as dead are pruned automatically, so a reinstalled or wiped device stops being a delivery target on its own.

</details>

## User preferences

Each user controls what they hear about. The preferences live on the server rather than on the device, so a toggle flipped on a phone also governs what shows up on the TV.

In the Moonfin apps, open **Settings > Integrations > Notifications**:

- **New Media Added**: anything new in the libraries they can see. Off by default. With it on, **New Episodes** picks all shows or only the ones they've started or favorited, and **Libraries** limits it to some libraries.
- **Recordings**: a recording they scheduled finished or came out short. On by default, on Jellyfin and Emby, and it needs **Detect incomplete recordings** on the Live TV tab.
- **New Request Notifications**: alerts when somebody submits a request. Only appears for users who can manage requests in Seerr. On by default, so a request manager hears about new requests without saving anything first.
- **Request Updates**: approved, declined, and added to your library. On by default.
- **Issue Updates**: new issues, replies, and resolutions. On by default.
- **Quiet Hours**: phones stay silent between two times, and get one summary when they end. Open apps still show everything.
- **Watch Party Alerts**: see [Watch Parties](Watch-Parties#party-alerts).
- **Notification History**: the last 50 notifications, with what's unread.

New Episodes, Libraries, Recordings, Quiet Hours and the history need Moonbase 3.2 or newer. In Moonfin apps older than 3.2 the Seerr switches are under **Settings > Integrations > Seerr**.

Turning any of them on for the first time on a phone or tablet also asks for the operating system notification permission.

**Send Test Notification**, on the same page, sends you a test notification as a banner in open apps and as a push to your phones and tablets, and says how many devices it reached. Quiet Hours don't hold it back. It needs Moonbase 3.1.1 or newer.

The same preferences are available over the API: `GET` and `POST` `/Moonfin/Notifications/Prefs`.

## Admin choices

The **Notifications** tab of the Moonbase admin page has the server's side:

- **Defaults for Users** sets what each switch starts at for people who haven't changed it themselves.
- **Notification Wording** changes the title and body of any notification, for example to put them in your language. Leave a field blank to keep the built-in text. Each one lists the placeholders it can use, like `{subject}`, and text inside `[[` and `]]` is left out when a value in it is empty.

The [Admin Guide](Admin-Guide#notifications) goes through every field.

## Stuck downloads

Moonbase can also tell people when the Radarr or Sonarr download behind a Seerr request gets stuck, and the apps can show why and let an admin get a different release. The notifications are on Jellyfin and Emby. Showing why and **Get a different release** work on Jellyfin, Emby and Plex.

### Notifications

Turn on **Notify when a request gets stuck** under Integrations > Stuck downloads in the Moonbase admin panel. It's off by default.

- Every 15 minutes the **Moonfin Stuck Download Check** scheduled task reads the queues of every Radarr and Sonarr set up in Seerr, 4K servers included.
- It needs Seerr turned on and a Seerr admin signed in to Seerr through a Moonfin app, since Moonbase reads the Radarr and Sonarr connection through that admin's session, the same as the [Calendar](Calendar). Without one the check is skipped.
- A download counts as stuck when it's import blocked or has failed, or when it has made no progress for **Stalled hours**, 6 by default and anywhere from 1 to 168. Time the download client holds it back on purpose, like queued or paused, doesn't count. Radarr and Sonarr retry an import on their own, so a blocked or failed download only counts once it's still that way on the next check.
- Each stuck download notifies once. Every server admin hears about it, and so does the person who requested it, as long as **Request updates** is on in their app.
- Admins see Radarr's or Sonarr's own message in the app, since the path in it is usually what they need. Requesters get it with server paths cut out, and the push to phones never carries paths.
- It arrives the same two ways as the other notifications, on screen in open apps and as a push on phones. Tapping it opens the title's Seerr page.

### Why a download is stuck

On a request in the apps, Moonbase reads that title's queue from Radarr or Sonarr and passes on their own status for it, such as import blocked, failed or stalled, with their messages. Anyone signed in can see it, and server paths are cut out for everyone but admins. When nothing is downloading yet, the apps say what Radarr or Sonarr is waiting on: **Searching indexers** while a search for the title is running, **Not found yet** with when Radarr last searched, **Not available yet**, or the release date. These need Moonbase 3.1.1 or newer. On Jellyfin and Emby it reads the same Radarr and Sonarr as the calendar, through Seerr. On Plex it reads the Sonarr and Radarr set in the Calendar section of the admin page.

Admins also get **Get a different release**. Moonbase removes the download from the download client, blocklists that release and lets Radarr or Sonarr search for another. For a season pack, every episode that shares the download goes with it.

The routes are in the [API Reference](API-Reference#download-queue).

## How notifications look on each client

**Everywhere:** a floating banner slides in with the title and body, sits for about seven seconds, and fades out. On phones, tablets, and desktop the banner is tappable. On TVs it's deliberately passive, so it never steals focus from the remote.

**Phones and tablets** also get a real operating system notification. New request notifications carry **Approve** and **Deny** buttons, so a decision can be made without opening the app. Tapping a notification while the app is closed launches it on the right screen.

**Desktop, Apple TV, and Android TV** show the in-app banner only, and only while the app is open. There's no push on these platforms, so anything that happens while the app is closed is caught up on next time you open it. **Moonfin Web** works the same way while its tab is open. Before Moonfin 2.7.0 the web app never received these banners at all.

**The Smart TV app (Tizen and webOS)** shows a small passive toast in the corner. Those platforms have no OS notification surface for third-party apps, so notifications arrive only while the app is open. From 3.2 the TV and Roku apps have the same switches and history under Settings > Integrations > Notifications, and a choice made on any device applies everywhere.

<details>
<summary><b>Advanced:</b> mobile permission details</summary>

- **Android 13 and newer** requires the `POST_NOTIFICATIONS` permission. The app asks for it when you turn on a notification toggle. If you dismissed the prompt, grant it under the system app settings for Moonfin, since Android won't ask twice.
- **iOS and iPadOS** ask for alert, badge, and sound permission the same way. Denied permission means banners inside the app still work while it's open, but nothing shows when it isn't.
- Official builds ship with the push capability and the APNs key wired up. If you build the iOS app from source, you need your own Firebase project and APNs key, otherwise the device never gets a push token and only in-app banners work.
- The Approve and Deny buttons use the running app's session when it's alive, and rebuild one from stored credentials when the app has been killed. If a decision fails, for example because the server is unreachable, a short "Couldn't approve" or "Couldn't deny" notification comes back with the reason.
- When the app is fully closed, iOS still renders the action buttons inline because the push carries the matching notification category, while Android shows a plain notification that opens the app when tapped.

</details>

## Troubleshooting

**Nothing arrives anywhere.** Check the provisioning status in the admin panel first. If it reports a foreign webhook, Seerr's single webhook slot is taken by something else. If it reports that no admin session is available, sign in to Seerr through Moonfin as a Seerr admin and try again.

**The status looks fine but no notifications land.** Seerr can't reach your server. Set Public Server URL to an address Seerr can actually hit, which is often just your LAN address and port, and re-provision. If you're behind a reverse proxy, also check that it forwards `/Moonfin/Seerr/Webhook`. Seerr's own logs show the failed webhook call.

**Some users get them and others don't.** Users only become targets once Moonbase has a stored Seerr session for them, so anyone who has never signed in to Seerr through Moonfin is invisible to the matching logic. Beyond that, check their notification toggles and their Seerr permissions.

**Availability notifications don't reach the requester.** Confirm your webhook payload includes `requestedBy_jellyfinUserId`. Re-provisioning rewrites the template for you.

**In-app banners work but nothing shows when the app is closed.** That's push. Confirm the device granted notification permission, that it signed in after push was set up so its token is registered, and that you're on a phone or tablet rather than a TV or desktop. Without a service account, **Send push notifications through the hosted Moonfin relay** has to be on. **Send Test Notification** under Settings > Integrations > Notifications in the app sends one right away and says how many devices it reached. Also check that Quiet Hours aren't on.

**Nothing for new movies and episodes.** **New Media Added** is off until the user turns it on, or until you set its default on the Notifications tab.

**Duplicate notifications.** Repeats of the same event for the same title are collapsed for a minute. Anything past that window is treated as a genuinely new event.

See [API Reference](API-Reference#seerr) for the full endpoint list.

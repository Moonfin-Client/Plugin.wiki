# Settings Sync

Moonbase stores each user's preferences on the server and shares them across every Moonfin client, so your setup follows you between devices. Change a setting on your phone, and your TV picks it up.

There is nothing to configure as a user. As long as the admin has **Moonbase Sync** enabled on the server, sync just works.

## How it works at a glance

- Each client keeps a local copy of your settings and pushes changes to the server.
- On startup a client fetches the server copy and merges it with its local copy. If both sides changed the same setting, the local one wins.
- Opening Moonfin on a new device with no local settings pulls everything from the server. This is how your setup carries over to a new client.
- Clients that are open and connected pick up changes, theme updates, and admin messages live, without a restart.

## Device profiles

Your settings live in a shared **global** profile that every device inherits. On top of that, you can override individual settings per device type: **desktop**, **mobile**, or **tv**. A device profile only stores the values you actually changed for that device, so everything you leave alone keeps flowing from global.

When a client asks for a setting, the server answers with the first value that's set, in this order:

1. The device profile (desktop, mobile, or tv)
2. The global profile
3. The admin defaults for that kind of device (TV, Desktop or Mobile)
4. The admin defaults for every device (Global)

If none of those set a value, the client falls back to its own built-in default.

<details>
<summary><b>Advanced:</b> the settings envelope</summary>

Settings are stored per user as one JSON file on the server, in a profiled envelope. [Data Locations](Data-Locations) covers exactly where it lives.

```json
{
  "schemaVersion": 2,
  "lastUpdated": 1740200000000,
  "lastUpdatedBy": "desktop",
  "syncEnabled": true,
  "global":  { "...": "base settings that every device inherits" },
  "desktop": { "...": "overrides for desktop only" },
  "mobile":  { "...": "overrides for mobile only" },
  "tv":      { "...": "overrides for TV only" },
  "tailoredSettings": { "global": ["..."] }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | int | `2` for the profiled format. Older flat (v1) files are migrated automatically on load |
| `lastUpdated` | long | When the envelope was last saved, in epoch milliseconds |
| `lastUpdatedBy` | string | The client id that last wrote it |
| `syncEnabled` | bool | Whether server sync is on for this user |
| `global` | profile | Base values that all devices inherit |
| `desktop`, `mobile`, `tv` | profile | Sparse overrides that apply only on that device type |
| `tailoredSettings` | object | Per profile, the settings an admin set for this one user. **Apply Defaults** leaves them alone. Only the admin routes write it |

Valid profile names are `global`, `desktop`, `mobile`, and `tv`.

</details>

<details>
<summary><b>Advanced:</b> startup and merge behavior</summary>

On startup a client pings `/Moonfin/Ping` to confirm the plugin is installed and sync is on, then fetches `/Moonfin/Settings`. What happens next depends on what already exists:

- **Local and server both exist, with a snapshot:** a three-way merge. For each setting, if only one side changed, that change is kept. If both sides changed the same setting, the local value wins.
- **Local and server both exist, no snapshot:** first sync on this client. Local wins, then the merged result is pushed back to the server.
- **Server only (fresh install or new browser):** the server settings are restored locally.
- **Local only:** the local settings are pushed to the server.

After merging, the result is saved as the new snapshot for next time. Every settings change also saves locally right away and, when the server is reachable, pushes to the server.

The `settingsUpdated` broadcast only fires when a save actually changed something, so a no-op save doesn't make other clients re-sync. Live updates only reach clients currently connected to the events stream (`/Moonfin/Settings/Stream`). Others catch up on their next startup.

</details>

## Admin side

- The dashboard's **User defaults** tab sets the admin default for every client setting, split into the same sections the apps use (Account, General, Appearance, Home Screen, Libraries, Details Page, Playback and Integrations). **Global** holds the defaults for every device, and **TV**, **Desktop** and **Mobile** hold ones that win over Global on that kind of device. A setting left on Not set (user decides), or Same as Global on a device, passes the next layer through.
- **Apply Defaults To Users** writes the defaults you set into users' stored settings, then emits a live update, so connected clients re-resolve immediately. Each profile's defaults go into the same profile, and Global's also go into every device profile a user already has, except where that device has its own default. You can push to everyone or to picked users, and push every default or only the settings you pick. Lists left empty count as not set, and settings you tailored for one user stay as they are.
- The **Editing** bar on that tab switches from everyone's defaults to one user's own settings. A value that differs from the defaults becomes **Tailored**: Apply Defaults leaves it alone, the user can still change it, and **Full reset** erases it.
- **Copy A User's Settings** copies one user's saved profiles onto other users, either merged into theirs or replacing whole profiles, or onto the defaults for everyone. API keys and hidden Continue Watching and Next Up items always stay with their owner.
- The sync toggle in the dashboard is labelled **Moonbase Sync**, at the top of the User defaults tab. Enabling it is required for the Seerr and ratings integrations.
- Admin broadcasts and server messages are delivered over the same live stream, and also go out as push to devices with a registered token. See [API Reference](API-Reference) for the endpoints.

<details>
<summary><b>Advanced:</b> file repair and quarantine</summary>

Plugin releases 1.9.1 through 2.0.0 could leave a user's settings file truncated if the server crashed or restarted mid-write, which broke sync for that user until their profile was reset. Current releases write these files atomically, and a repair pass runs at startup as the **Moonfin Settings File Repair** scheduled task (also runnable manually from Dashboard > Scheduled Tasks):

- Healthy files are never touched.
- Truncated settings files are repaired when a usable prefix survives, and the global profile usually comes back intact.
- Anything unrecoverable is moved, never deleted, to `plugins/configurations/Moonfin/quarantine/` (`settings/`, `notifications/`, `seerr-sessions/` subfolders) with a UTC timestamp suffix, so support can inspect it later.
- The task logs a per-store summary line (scanned / healthy / salvaged / recovered / quarantined).

The quarantine folder is safe to clear once affected users confirm their settings look right. On Emby the boot-time repair runs automatically after plugin startup, and the dashboard task there exists for manual re-runs.

</details>

## Synced settings

Everything below can be set on `global` and optionally overridden per device profile. Names are the JSON property names. Notification choices, like New Media and Quiet Hours, aren't in this list. They're kept per user on the server, see [Seerr Notifications](Seerr-Notifications#user-preferences). Not every client uses every setting yet: the server stores the full set, and each client reads and writes the ones it supports while preserving the rest untouched.

### Integrations

| Setting | Type | Description |
|---------|------|-------------|
| `seerrEnabled` | bool | Enable Seerr integration |
| `seerrApiKey` | string | Seerr API key |
| `seerrHideNsfw` | bool | Hide adult results from Seerr |
| `seerrBlockNsfw` | bool | The older name of `seerrHideNsfw`, from before 3.2 |
| `seerrRows` | object | Which Seerr discovery rows show and their order |
| `mdblistEnabled` | bool | Enable MDBList ratings |
| `mdblistApiKey` | string | MDBList API key |
| `mdblistRatingSources` | list | Which rating sources to pull from MDBList |
| `mdblistShowRatingNames` | bool | Show the rating source names |
| `homeRowsMdblistEnabled`, `mediaBarMdblistEnabled` | bool | Show MDBList ratings in the home row info area or on the media bar |
| `homeRowsMdblistRatingSources`, `mediaBarMdblistRatingSources` | list | Which rating sources the home rows or the media bar show, in order. The ratings endpoint answers with these sources too |
| `homeRowsMdblistShowRatingNames`, `mediaBarMdblistShowRatingNames` | bool | Show the rating source names on home rows or the media bar |
| `homeRowsMdblistShowRatingBadges`, `mediaBarMdblistShowRatingBadges` | bool | Show rating badges on home rows or the media bar |
| `homeRowsTmdbEpisodeRatingsEnabled` | bool | Show TMDB episode ratings in the home row info area |
| `mdblistShowRatingBadges` | bool | Show rating badges |
| `tmdbApiKey` | string | TMDB API key |
| `tmdbEpisodeRatingsEnabled` | bool | Enable per-episode ratings from TMDB |

### Seerr rows fields

| Field | Type | Description |
|-------|------|-------------|
| `trendingMovies` | bool | Show the trending movies row |
| `trendingTv` | bool | Show the trending TV row |
| `popularMovies` | bool | Show the popular movies row |
| `popularTv` | bool | Show the popular TV row |
| `upcomingMovies` | bool | Show the upcoming movies row |
| `upcomingTv` | bool | Show the upcoming TV row |
| `rowOrder` | list | The order of the Seerr rows |

### Navbar and appearance

| Setting | Type | Description |
|---------|------|-------------|
| `navbarPosition` | string | Navbar placement (top, left, bottom) |
| `navbarColor` | string | Navbar color |
| `navbarOpacity` | int | Navbar opacity |
| `navbarAlwaysExpanded` | bool | Keep the navbar expanded |
| `topNavbarStyle` | string | Style of the top bar (classic, tabline, atlas) |
| `sidebarStyle` | string | Style of the sidebar (classic, reel, mosaic) |
| `bottomNavbarStyle` | string | Style of the phone and tablet bottom navbar (dock, split, strip) |
| `bottomNavbarTabs` | list | Up to three tabs between Home and You on the bottom navbar (search, libraries, favorites, genres, liveTv, discover). Empty lets each device pick them from the nav buttons |
| `focusColor` | string | Accent color for focused items |
| `visualTheme` | string | Selected built-in theme |
| `customThemeId` | string | Selected custom theme id |
| `watchedIndicator` | string | Style of the watched indicator |
| `cardFocusExpansion` | bool | Expand cards when focused |
| `posterSize` | string | Poster size |
| `seasonalSurprise` | string | Seasonal particle effect on Home (none, snow, christmas, fireworks, confetti, petals, fireflies, leaves, halloween, valentines, easter, pride, lunar, diwali) |
| `seasonalFollower` | bool | Focus Follower, a holiday piece that follows what's selected on Home while its effect is on |
| `seasonalDensity` | string | How many seasonal particles are on screen at once (light, normal, heavy) |
| `showPosterLabels` | bool | Draw the admin's poster labels, like 4K or HDR, on posters |
| `seerrBadgeStyle` | string | How Seerr's status shows on posters (badge, banner) |
| `dateFormat` | string | How calendar and release dates are written (system, monthDay, dayMonth) |
| `seasonalRowEnabled` | bool | Show the seasonal Home row of holiday movies. Off by default |
| `seasonalRowCountry` | string | Country the seasonal row follows: `auto`, an ISO alpha-2 code (`US`, `CA`) or `other` |
| `seasonalRowHiddenHolidays` | string[] | Holidays the user switched off (newYear, valentines, easter, pride, halloween, thanksgiving, christmas, lunarNewYear, diwali) |
| `seasonalRowAllYear` | bool | Show the seasonal row outside the holiday dates too, a different shown holiday each day. Off by default |
| `homeBackdropEnabled` | bool | Show the backdrop behind the home screen |
| `homeBackdropStyle` | string | How TV and desktop draw the home backdrop (fullScreen, corner, top). Off is written as `homeBackdropEnabled` false |
| `detailsBackdropEnabled` | bool | Show the backdrop behind the Classic details screen |
| `detailsBackdropSize` | string | How phones size the details backdrop (fullScreen, fit) |
| `keyboardStyle` | string | On-screen keyboard on TV (native, classic, glass, docked) |
| `showLibrariesIndividually` | bool | Give each library its own navigation bar button instead of the Libraries menu |
| `browsingBlur` | string | Blur behind browsing screens |
| `showServerMessagesButton` | bool | Show the server messages button in the navigation. Off by default, and hidden automatically on clients that don't support messages |
| `clockBehavior` | string | Clock Display (always, inMenus, never) |
| `desktopUiScale` | string | UI Scaling (small, medium, large, extraLarge, grandparents, greatGrandparents) |
| `diagnosticLoggingEnabled` | bool | Record server requests, playback and subtitle activity so problems can be traced |
| `glassQuality` | string | Quality of the glass blur effect |
| `interfaceStyle` | string | Automatic adapts to your device. Choose Apple or Material to lock the look (automatic, apple, material) |
| `languageOverride` | string | Interface language, or system to follow the device |
| `loadingAnimationImage` | string | Loading Animation Image (none, moonfinLogo, spinner, runner, moonPhases, moonfinPhases, neonfinPhases) |
| `loadingAnimationPosition` | string | Loading Animation Position (topLeft, topCenter, topRight, middleLeft, middle, middleRight, bottomLeft, bottomCenter, bottomRight, bouncing) |
| `loadingAnimationSize` | string | Loading Animation Size (thumbnail, small, medium, large) |
| `loadingAnimationSpeed` | string | Loading Animation Speed (slow, moderate, fast, ultra) |
| `preferSystemImeKeyboard` | bool | Use your device input method by default for text entry |
| `showLoadingAnimationText` | bool | Show Loading Animation Text |
| `updateNotificationsEnabled` | bool | Show app update notifications when a new release is available |
| `use24HourClock` | bool | Use 24-hour time formatting wherever the clock is shown |

### Details screen

| Setting | Type | Description |
|---------|------|-------------|
| `detailScreenStyle` | string | Detail screen style, like classic, modern, spotlight or marquee. The full list is in the [Admin Guide](Admin-Guide#user-defaults) |
| `detailExpandedTabs` | bool | Show the detail screen tabs expanded |
| `useDetailedSubHeadings` | bool | Use detailed sub-headings |
| `detailsScreenBlur` | string | Detail screen backdrop blur |
| `detailsBackdropBlur` | int | Detail backdrop blur amount |
| `detailsBackdropOpacity` | int | Detail backdrop opacity |
| `detailsBackdropShuffle` | bool | Shuffle Backdrops, so the detail screen cycles through a title's backdrops |
| `detailsBackdropIntervalMs` | int | How long each of those backdrops stays, in milliseconds |
| `hideDetailsMediaDescriptionMovie`, `hideDetailsMediaDescriptionShow`, `hideDetailsMediaDescriptionSeason`, `hideDetailsMediaDescriptionEpisode`, `hideDetailsMediaDescriptionBoxSet` | bool | Hide the description on the detail screen of movies, shows, seasons, episodes or collections, for spoiler-free browsing |
| `hideDetailsMediaDescription` | bool | The older single switch for hiding episode descriptions, kept for older apps |
| `detailOriginalTitleMode` | string | Show Original Title on the detail screen (off, replace, subtitle, parentheses) |
| `detailShowFullDate` | bool | Show the full release or air date instead of only the year |
| `minimalistEpisodeDetails` | bool | Show each episode's description, runtime and progress on the Minimalist style's episode cards |
| `detailUseSeriesThumbnails` | bool | Use the series thumbnail instead of the episode still |
| `detailTrailersExternal` | bool | Open remote trailers in the external app instead of the built-in player |
| `recommendationSystemSource` | string | Source used for recommended and similar media on detail pages (local for Moonfin, server, online for TMDB, hybrid) |
| `detailShowTechnicalDetails` | bool | Show codec, resolution, and stream information in banner summary |
| `seerrShowMissingCollectionItems` | bool | Include missing items on Collection pages |
| `personPageGroupItems` | bool | Group a person's credits by type on their page |
| `personPageSortOption` | string | Person Page Sort (alphabetical, releaseDateDesc, releaseDateAsc) |
| `recommendationsApplyParentalRatingCap` | bool | Filter recommendations to not exceed the current item's age rating |
| `showSeerrAvailabilityBadges` | bool | Show Seerr availability badges on a show's seasons on the detail screen |
| `detailButtonsMaxVisible` | int | How many action buttons a detail screen shows before the rest move under its ellipsis button. 0 leaves it to the style |

### Toolbar buttons

| Setting | Type | Description |
|---------|------|-------------|
| `showShuffleButton` | bool | Show the Surprise Me button, called Shuffle before |
| `showGenresButton` | bool | Show the genres button |
| `showFavoritesButton` | bool | Show the favorites button |
| `showLiveTvButton` | bool | Show the Live TV button in the navigation. Clients with no Live TV hide it regardless |
| `showCastButton` | bool | Show the cast button |
| `showSyncPlayButton` | bool | Show the Watch Parties button, which was the SyncPlay button |
| `showLibrariesInToolbar` | bool | Show libraries in the toolbar |
| `shuffleContentType` | string | What shuffle pulls from (movies, shows, both) |
| `showDownloadsButton` | bool | Show the downloads button in the navigation |
| `showFriendsButton` | bool | Show the Friends button from the Achievement Badges plugin in the navigation. Off by default, and only shown where that plugin has friends turned on |
| `showSeerrButton` | bool | Show the Seerr button in the navigation bar |
| `showCalendarButton` | bool | Show the Calendar button in the navigation |

### Detail and playback button layouts

Each of these comes in a `Tv`, `Mobile`, and `Desktop` variant, so the layout you build for one form factor doesn't disturb the others.

| Setting | Type | Description |
|---------|------|-------------|
| `detailButtonOrderTv`, `detailButtonOrderMobile`, `detailButtonOrderDesktop` | list | Order of the action buttons on the detail screen |
| `osdButtonOrderTv`, `osdButtonOrderMobile`, `osdButtonOrderDesktop` | list | Order of the buttons on the playback OSD |
| `hiddenDetailButtonsTv`, `hiddenDetailButtonsMobile`, `hiddenDetailButtonsDesktop` | list | Detail screen buttons to hide |
| `hiddenOsdButtonsTv`, `hiddenOsdButtonsMobile`, `hiddenOsdButtonsDesktop` | list | Playback OSD buttons to hide |
| `detailMetadataOrderTv`, `detailMetadataOrderMobile`, `detailMetadataOrderDesktop` | list | Order of the items in the detail screen metadata row (year, parentalRating, runtimeAndSeasons, status, upcomingEpisodeDate, genres, seerrAvailability) |
| `hiddenDetailMetadataTv`, `hiddenDetailMetadataMobile`, `hiddenDetailMetadataDesktop` | list | Detail screen metadata items to hide |
| `hiddenDetailSectionsTv`, `hiddenDetailSectionsMobile`, `hiddenDetailSectionsDesktop` | list | Detail screen sections to hide, such as cast, chapters, extras or the Seerr sections. A hidden section is hidden in every detail screen style |

### Media bar

| Setting | Type | Description |
|---------|------|-------------|
| `desktopMediaBarProvider` | string | Which provider backs the desktop media bar |
| `mediaBarMode` | string | Media bar mode |
| `mediaBarSourceType` | string | What the media bar draws (random, recentlyAdded, recentlyReleased, newReleases). The older library and collection values read as random |
| `mediaBarSortOrder` | string | The order of the media bar's titles (default, random, dateAddedDesc, dateAddedAsc, releaseDateDesc, releaseDateAsc) |
| `mediaBarFollowedFirst` | bool | Followed Series First, so series the user has started or favorited go first in the bar |
| `mediaBarContentType` | string | Which item types the media bar shows (both, movies, tvshows) |
| `mediaBarLibraryIds` | list | Library ids feeding the media bar |
| `mediaBarCollectionIds` | list | Collection ids feeding the media bar |
| `mediaBarExcludedGenres` | list | Genres to exclude |
| `mediaBarNewReleaseBanner` | bool | Flag series that have a new season or new episodes that aired recently |
| `mediaBarNewReleaseDays` | int | How many days after an episode airs it still counts as new, for the banner and the newReleases source (7, 14, 30, 60, 90) |
| `mediaBarNewReleaseKinds` | string | Which titles the banner labels, comma separated (newSeries, newSeason, newEpisodes, newMovie) |
| `mediaBarNewMovieDays` | int | How many days after its release a movie still counts as new (30, 60, 90, 120, 180, 365) |
| `mediaBarNewMovieDetail` | bool | Show the movie's tagline under the New Movie label |
| `mediaBarItemCount` | int | Number of items |
| `mediaBarOpacity` | int | Overlay opacity |
| `mediaBarOverlayColor` | string | Overlay color |
| `mediaBarAutoAdvance` | bool | Auto-advance slides |
| `mediaBarIntervalMs` | int | Auto-advance interval in milliseconds |
| `mediaBarTrailerPreview` | bool | Play trailer previews |
| `mediaBarTrailerAudio` | bool | Enable trailer audio |
| `trailerVolume` | int | How loud media bar trailers play, in percent |
| `mediaBarRowPeek` | bool | Peek Home Rows, the top half of the first home row along the bottom of the media bar on TV and desktop |
| `mediaBarExternalLists` | list | The outside lists the media bar also draws from, by each list's home row id. No admin default |
| `episodePreviewEnabled` | bool | Enable episode previews |
| `mediaPreviewMode` | string | What a focused home card plays while `episodePreviewEnabled` is on (media, trailer) |
| `previewAudioEnabled` | bool | Enable preview audio |
| `previewVolume` | int | How loud card previews play, in percent |

### Home rows

| Setting | Type | Description |
|---------|------|-------------|
| `homeSections` | list | The full home layout, including dynamic plugin sections. Newer clients prefer this |
| `homeRowOrder` | list | The legacy ordered list of built-in rows |
| `homeRowsStyle` | string | Home rows rendering style (v1 for Classic, v2 for Modern, carousel) |
| `homeRowsImageType` | string | Home rows image type (poster, thumb, banner) |
| `homeRowsImageTypeOverride` | bool | Override the home rows image type |
| `homeRowTypes` | string | Each Home row's own type, details and image type, as a JSON string keyed by `all` and the row names. Apps still send the older fields above for older apps. No admin default |
| `homeImageTypeContinueWatching` | string | Image type for the Continue Watching row |
| `homeRowImageTypes` | string | Per-row image types for the Classic row type, as `row:type` pairs joined by commas (poster, thumb, banner) |
| `continueWatchingDefaultAction` | string | What selecting a Continue Watching or Next Up card does (details, play) |
| `homeImageUseSeriesImage` | bool | Use the series image instead of the episode image |
| `fullScreenRows` | bool | Full-screen home rows |
| `mergeContinueWatchingNextUp` | bool | Merge Continue Watching with Next Up |
| `nextUpMaxDays` | int | How many days a show stays in Next Up after you last watched it |
| `displayFavoritesRows` | bool | Show favorites rows |
| `displayCollectionsRows` | bool | Show collections rows |
| `displayGenresRows` | bool | Show genres rows |
| `displaySeerrRows` | bool | Show Seerr rows |
| `displayPlaylistsRows` | bool | Show playlists rows |
| `displayAudioRows` | bool | Show audio rows |
| `favoritesRowSortBy` | string | Sort order for favorites rows |
| `collectionsRowSortBy` | string | Sort order for collections rows |
| `genresRowSortBy` | string | Sort order for genres rows |
| `genresRowItemFilter` | string | Item filter for genres rows |
| `playlistsRowSortOrder` | string | Sort order for playlists rows |
| `audioRowsSortOrder` | string | Sort order for audio rows |
| `favoritesRowSortOrder` | string | Ascending or descending for favorites rows |
| `collectionsRowSortOrder` | string | Ascending or descending for collections rows |
| `genresRowSortOrder` | string | Ascending or descending for genres rows |
| `displayStudiosRows` | bool | Show the studios row |
| `studiosRowSortBy` | string | Sort key for the studios row |
| `studiosRowSortOrder` | string | Ascending or descending for the studios row |
| `studiosRowSelectedIds` | string | The studios chosen for the row |
| `imdbRowsSortBy`, `tmdbRowsSortBy`, `seerrRowsSortBy` | string | Sort key for IMDb, TMDB and Seerr rows (none, name, releaseDate, rating, popularity, shuffle) |
| `imdbRowsSortOrder`, `tmdbRowsSortOrder`, `seerrRowsSortOrder` | string | Ascending or descending for IMDb, TMDB and Seerr rows |
| `recentlyReleasedSeriesType` | string | Whether the Recently Released row lists series, seasons, or episodes |
| `hideWatchedInRecentRows` | bool | Hide watched titles from the Recently Added and Recently Released rows. On Jellyfin and Emby, Moonbase also sets the user's own Hide played in latest to match |
| `hideHomeWatchProgress` | bool | Hide watch progress on Home posters |
| `hideHomeUnwatchedCount` | bool | Hide unwatched counts on Home posters |
| `hideHomeMediaDescription` | bool | Hide episode descriptions on home rows, for spoiler-free browsing |
| `mediaTypeBadgeBehavior` | string | When the media type badge shows on home row cards |
| `modernHomeRowsPadding` | int | Vertical space between rows |
| `classicHomeRowsPadding` | int | Vertical space between rows |
| `modernCardsOnMyMediaRow` | bool | Display customizable posters that expand on focus. Disable to always show landscape thumbnail |
| `homeRowInfoOverlay` | bool | Show title and metadata when browsing home rows |
| `nextUpBehavior` | string | Extended shows a full card with episode artwork and description. Minimal shows a compact countdown overlay. Disabled hides the prompt entirely |
| `nextUpTimeout` | int | How long the Next Up prompt stays on screen |
| `stillWatchingBehavior` | string | Still Watching prompt, and after how many consecutive episodes it appears (disabled, short_, medium, long_, veryLong) |

### Home sections fields

| Field | Type | Description |
|-------|------|-------------|
| `kind` | string | Section kind, built-in or a dynamic plugin section |
| `type` | string | The row key for built-in sections |
| `enabled` | bool | Whether the section shows |
| `order` | int | Position of the section on the home screen |
| `serverId` | string | Owning server for multi-server setups |
| `pluginSource` | string | Source plugin for dynamic sections |
| `pluginSection` | string | The plugin's section identifier |
| `pluginAdditionalData` | string | Extra data the plugin section needs |
| `pluginDisplayText` | string | Display label for the plugin section |

Custom home rows propagate across device profiles. A row created on one profile shows up on the others in a disabled state, edits to it propagate, and deleting it removes it everywhere.

### Since You Watched and Rewatch rows

| Setting | Type | Description |
|---------|------|-------------|
| `displaySinceYouWatchedRows` | bool | Show Since You Watched rows |
| `sinceYouWatchedSource` | string | Source for those rows |
| `sinceYouWatchedSourceType` | string | Source type |
| `sinceYouWatchedSourceItem` | string | Specific source item |
| `sinceYouWatchedNumRows` | int | How many rows to show |
| `sinceYouWatchedIncludeWatched` | bool | Include already-watched items |
| `displayRewatchRow` | bool | Show the rewatch row |
| `rewatchSortBy` | string | Sort order for the rewatch row |
| `rewatchIncludeMovies` | bool | Include movies |
| `rewatchIncludeShows` | bool | Include shows |
| `rewatchIncludeCollections` | bool | Include collections |
| `sinceYouWatched1Enabled` | bool | Since You Watched Row 1 |
| `sinceYouWatched2Enabled` | bool | Since You Watched Row 2 |
| `sinceYouWatched3Enabled` | bool | Since You Watched Row 3 |
| `sinceYouWatched4Enabled` | bool | Since You Watched Row 4 |
| `sinceYouWatched5Enabled` | bool | Since You Watched Row 5 |

### Library and playback

| Setting | Type | Description |
|---------|------|-------------|
| `oledMode` | string | True black backgrounds for OLED screens |
| `mergeRecentRowsByType` | bool | Merge the Recently Added and Recently Released rows by type |
| `collectionsRowShowEpisodes` | bool | Show individual episodes in the collections row |
| `playlistsRowShowEpisodes` | bool | Show individual episodes in the playlists row |
| `mediaBarTrailerCaptions` | bool | Show captions on media bar trailer previews |
| `enableMultiServerLibraries` | bool | Aggregate libraries across servers |
| `mergeLibrariesByType` | bool | With multi-server libraries on, show one Movies library and one TV Shows library for every server, listing a title several servers hold once |
| `enableFolderView` | bool | Enable folder view. Only older apps read it. Current apps turn folder view on per library, and that stays on the device |
| `showBookDiscoverTab` | bool | The discovery tab in book and audiobook libraries, which browses titles from Open Library and LibriVox |
| `bookFoldersAsSeries` | bool | Use the folders books sit in as their series, instead of the books' metadata |
| `playlistsGroupByType` | bool | Group by Type in playlists |
| `libraryOriginalTitleMode` | string | Show Original Title in libraries (off, replace, parentheses) |
| `kidsModeShowIds`, `kidsModeMovieIds`, `kidsModeGameIds` | list | What a child sees on My Shows, My Movies and My Games in Kids Mode. Empty shows everything their account can open. Set by an admin, see the [Admin Guide](Admin-Guide#kids-mode) |
| `kidsModeGrownUps` | list | Who a child can ask to leave Kids Mode, each with a `userId` and the `title` the child sees. Set by an admin |
| `confirmExit` | bool | Ask before exiting |
| `blockedRatings` | list | Content ratings to hide |
| `themeMusicEnabled` | bool | Enable theme music |
| `themeMusicOnHomeRows` | bool | Play theme music on home rows |
| `themeMusicVolume` | int | Theme music volume |
| `themeMusicLoop` | bool | Loop theme music |
| `hiddenContinueWatchingItems` | string | Items hidden from Continue Watching |
| `hiddenNextUpSeries` | string | Series hidden from Next Up |
| `personalRatingStyle` | string | Whether your own rating reads as a like, five stars, or a score out of ten |
| `personalRatingIntervals` | int | How many steps your own rating has: 6 for whole stars, 11 for half stars or whole numbers out of ten, 21 for quarter stars or half points, 41 for quarter points |
| `cinemaModeEpisodesEnabled` | bool | Run Cinema Mode pre-rolls before TV episodes as well as movies |
| `mediaSegmentActions` | string | The skip action chosen for each media segment type |
| `mediaSegmentAutoHide` | string | Whether and when the skip button hides itself |
| `playerSwipeGestures` | bool | Volume and brightness swipe gestures in the mobile player |
| `desktopScrollSensitivity` | int | Scroll wheel and trackpad sensitivity on desktop |
| `crashReportsEnabled` | bool | Whether captured crash reports are uploaded to the server. Capture itself is always local |
| `defaultAudioLanguage` | string | Preferred audio language as an ISO 639-2 code, or `auto` to follow the server |
| `fallbackAudioLanguage` | string | Audio language to try when no track matches the preferred one. Empty means none |
| `defaultSubtitleLanguage` | string | Preferred subtitle language as an ISO 639-2 code. Empty means none |
| `fallbackSubtitleLanguage` | string | Subtitle language to try when no track matches the preferred one. Empty means none |
| `subtitlesHdrSeparate` | bool | Use a separate subtitle style during HDR playback |
| `subtitlesHdrTextColor` | string | HDR subtitle text color |
| `subtitlesHdrTextStrokeColor` | string | HDR subtitle outline color |
| `subtitlesHdrBackgroundColor` | string | HDR subtitle background color |
| `subtitlesHdrTextSize` | double | HDR subtitle text size |
| `subtitlesHdrOffsetPosition` | double | HDR subtitle vertical offset |
| `subtitlesHdrTextWeight` | int | HDR subtitle font weight |
| `allGenresImageType` | string | Genres Page Image Type (poster, thumb, banner) |
| `audioRowsSortBy` | string | Audio Rows Sorting (name, dateAdded, premiereDate, runtime, random) |
| `audioSortOption` | string | Music Sorting (name, release_year, date_added) |
| `autoplayNextEpisode` | bool | Automatically play the next episode when available |
| `bookLibraryStyle` | string | Book Library Style, the layout of book and audiobook libraries (classic, readingRoom, bookstore) |
| `defaultFavoritesFilter` | string | Which media type the Favorites page opens on. Empty shows everything |
| `displayAudioAlbumArtists` | bool | Show the Album Artists row in music libraries |
| `displayAudioAlbums` | bool | Show the Albums row in music libraries |
| `displayAudioArtists` | bool | Show the Artists row in music libraries |
| `displayAudioFavorites` | bool | Show the Favorites row in music libraries |
| `displayAudioLastPlayed` | bool | Show the Recently Played row in music libraries |
| `displayAudioLatest` | bool | Show the Latest row in music libraries |
| `displayAudioPlaylists` | bool | Show the Playlists row in music libraries |
| `epgMobileView` | string | Live TV guide layout on mobile (list, grid) |
| `favoritesViewStyle` | string | Favorites View (home, library) |
| `groupItemsIntoCollections` | bool | Hide Collection associated library items when browsing libraries |
| `hideBackdropsInLibraries` | bool | Hide backdrops when browsing libraries. Clients show it as a Library Backdrops switch that is on when this is false |
| `hideLibraryWatchProgress` | bool | Hide watch progress on library posters |
| `hideLibraryUnwatchedCount` | bool | Hide unwatched counts on library posters |
| `libraryCardTitles` | bool | Titles Under Posters, the title and details under each card in library grids |
| `libraryPosterSize` | string | Library Card Size (small, medium, large, extraLarge) |
| `libraryStyle` | string | Video Library Style, the layout of the controls at the top of library pages (classic, modern, docked) |
| `liveTvChannelSortBy` | string | Channel Sorting (number, name, favoritesFirst) |
| `liveTvDirectPlayEnabled` | bool | Enable direct play for Live TV |
| `maxBitrate` | string | Cap the streaming bitrate. Content above this threshold will be transcoded to fit |
| `maxVideoResolution` | string | Cap the video resolution. Content above this threshold will be transcoded to fit |
| `mediaQueuingEnabled` | bool | Queue the next item automatically during playback |
| `mediaSegmentCountdown` | string | Skip Button Countdown (progressBar, timer, both, none) |
| `musicLibraryStyle` | string | Music Library Style, the layout of music libraries (classic, quickAccess, immersive) |
| `osdLockEnabled` | bool | Show a lock button that blocks touch input until long-pressed |
| `showChapterMarkers` | bool | Chapter Marks, which mark where each chapter starts on the seek bar |
| `playerZoomMode` | string | How video that does not match the screen shape is displayed |
| `playlistPosterSize` | string | Playlist Card Size (small, medium, large, extraLarge) |
| `playlistsRowSortBy` | string | How the playlists row is sorted |
| `replaceSkipOutroWithNextUp` | bool | Only applies when the outro asks before skipping and Next Up is on |
| `resumeLastQueueOnPlay` | bool | Resume the previous play queue when playback starts |
| `resumeSubtractDuration` | string | Automatically rewinds slightly when resuming an in-progress video (0, 5, 10, 15, 30) |
| `showDescriptionOnPause` | bool | Dim video and show overview text while paused |
| `showMediaDetailsOnLibraryPage` | bool | Show details of the selected item at the top of Library pages |
| `skipBackLength` | int | How far the rewind button jumps |
| `skipForwardLength` | int | How far the fast forward button jumps |
| `unpauseRewindDuration` | int | Rewinds slightly when unpausing playback |
| `videoStartDelay` | int | Delay applied before video playback starts |
| `controlsHideDelay` | int | Hide Controls After, how long the player controls stay up after the last button press, tap or mouse move, in milliseconds (1000, 3000, 5000) |
| `hdrControlsDimming` | int | Dim Controls in HDR, how much the player controls dim while HDR video plays, in percent. 0 is off |

### Subtitles and audio tracks

| Setting | Type | Description |
|---------|------|-------------|
| `assDirectPlay` | bool | Direct play ASS/SSA subtitles |
| `audioNightMode` | bool | Compress dynamic range |
| `cinemaModeEnabled` | bool | Play trailers/prerolls before a main feature |
| `cinemaModeSkipEnabled` | bool | Show a Skip button during Cinema Mode pre-rolls |
| `pgsDirectPlay` | bool | Direct play PGS subtitles |
| `preferAudioDescription` | bool | Prefer audio description tracks over normal tracks |
| `preferDefaultAudioTrack` | bool | Pick the track the file marks as default before matching languages |
| `preferSdhSubtitles` | bool | Prioritize SDH/CC subtitle tracks when auto-selecting |
| `preferTextSubtitles` | bool | Rank text subtitles above PGS and VobSub when auto-selecting |
| `preferExternalSubtitles` | bool | Rank external subtitle files above embedded tracks when auto-selecting |
| `subtitleMode` | string | When subtitles should load automatically (flagged, always, foreign, forced, none) |
| `quickSubtitleToggle` | bool | Quick Subtitle Toggle in the player |
| `quickSubtitleToggleToast` | bool | Show a short message when that toggle turns subtitles on or off |
| `subtitleTextStrokeColor` | string | Subtitle outline color |
| `subtitlesBackgroundColor` | string | Subtitle background color |
| `subtitlesOffsetPosition` | double | Subtitle vertical offset |
| `subtitlesTextColor` | string | Subtitle text color |
| `subtitlesTextSize` | double | Subtitle text size |
| `subtitlesTextWeight` | int | Subtitle font weight |
| `subtitlesUseEmbeddedFontSizes` | bool | Apply font-size hints embedded in the subtitle track. Disable to use the subtitle size from your style preferences |
| `subtitlesUseEmbeddedStyles` | bool | Apply colours, fonts, and positioning embedded in the subtitle track. Disable to use your caption style preferences instead |
| `subtitlesStrokeWidth` | int | Subtitle outline width |
| `subtitlesShadow` | bool | Draw a shadow behind subtitle text |
| `subtitlesShadowIntensity`, `subtitlesShadowOffset`, `subtitlesShadowBlur` | int | The subtitle shadow's intensity, offset and blur |
| `subtitlesFont` | string | Subtitle font, downloaded from Google Fonts the first time it's picked. Empty uses the built-in one |

### Downloads

| Setting | Type | Description |
|---------|------|-------------|
| `autoDownloadBackgroundRefresh` | bool | Let the OS wake the app in the background to run subscription checks (iOS Background App Refresh) |
| `autoDownloadDeleteAfterHours` | int | Hours after an auto-downloaded episode was watched before it is deleted: 0 right away, -1 never |
| `autoDownloadEnabled` | bool | Master switch for auto-download subscriptions. Off pauses every subscription without forgetting it |
| `autoDownloadKeepUnwatched` | int | How many unwatched episodes a subscription keeps downloaded or in flight at once. 0 means no cap |
| `defaultDownloadQuality` | string | Quality downloads are fetched at |
| `downloadStorageLimitMb` | int | Cap on total download storage in megabytes. 0 means no cap |
| `downloadWifiOnly` | bool | Only download while on Wi-Fi |
| `reportDownloadsAsActivity` | bool | Report playback of downloaded items back to the server |

### Screensaver

| Setting | Type | Description |
|---------|------|-------------|
| `screensaverBackdrop` | string | Screensaver Backdrop (library, black, moonfin, calm, neonPulse, aurora) |
| `screensaverClockMode` | string | Clock style the screensaver shows |
| `screensaverCollectionIds` | list | Collection ids the screensaver draws art from |
| `screensaverComponent` | string | Screensaver Additional Component (none, moonfinLogo, clock, runner) |
| `screensaverContentType` | string | What the Library Art backdrop shows (both, movies, tvshows) |
| `screensaverDimming` | int | Dimming Level |
| `screensaverEnabled` | bool | Enable the built-in screensaver |
| `screensaverExcludedGenres` | list | Genres the screensaver leaves out |
| `screensaverLibraryIds` | list | Library ids the screensaver draws art from |
| `screensaverMaxAgeRating` | string | Highest age rating the screensaver will show art from |
| `screensaverMode` | string | Screensaver Mode (TV clients only) |
| `screensaverMovement` | string | Screensaver Component Movement (staticCorner, slow, moderate, fast, ultra) |
| `screensaverPosition` | string | Applies when the component movement is Static (topLeft, topCenter, topRight, middleLeft, middle, middleRight, bottomLeft, bottomCenter, bottomRight) |
| `screensaverRequireRating` | bool | Only show rated content |
| `screensaverSize` | string | Screensaver Component Size (thumbnail, small, medium, large) |
| `screensaverTimeout` | string | Idle time before the screensaver starts |
| `screensaverDuringAudio` | bool | Show During Music and Audiobooks, so the screensaver can start while audio plays |
| `sleepAfterIdle` | int | Let TV Sleep After, the minutes without a button press before Moonfin hands the TV back to its own screensaver and sleep timer (0 is off, 15, 30, 60, 120) |

### Watch Parties and SyncPlay

| Setting | Type | Description |
|---------|------|-------------|
| `syncPlayAdvancedCorrectionEnabled` | bool | Enable fine-grained sync logic |
| `syncPlayEnableSyncCorrection` | bool | Automatically adjust playback to stay in sync |
| `syncPlayEnabled` | bool | The Watch Parties switch. It turns watching together on or off, Moonbase's watch parties and SyncPlay alike, and the Watch Parties button only shows while it's on. The name is left over from when it only covered SyncPlay |
| `syncPlayExtraTimeOffset` | double | A fixed offset added to the group position, for displays that lag |
| `syncPlayMaxDelaySpeedToSync` | double | Largest drift still corrected by changing speed instead of seeking, in milliseconds |
| `syncPlayMinDelaySkipToSync` | double | Smallest drift that triggers a seek correction, in milliseconds |
| `syncPlayMinDelaySpeedToSync` | double | Smallest drift that triggers a speed correction, in milliseconds |
| `syncPlaySpeedToSyncDuration` | double | How long a speed correction runs, in milliseconds |
| `syncPlayUseSkipToSync` | bool | Use seeking to sync |
| `syncPlayUseSpeedToSync` | bool | Use playback speed adjustment to sync |
| `watchPartyAlerts` | bool | Party alerts: hear when someone on the server starts a party the user can watch. Off by default. Moonbase reads it from the user's `global` profile to decide who gets the push |
| `watchPartyChatOverlay` | bool | Show new chat messages over the video for a few seconds. On by default |
| `watchPartyService` | string | What a Jellyfin user starts: `moonbase` (a watch party, the default) or `syncplay`. Rooms of both kinds can be joined either way |

### Calendars

| Setting | Type | Description |
|---------|------|-------------|
| `enableRadarrCalendar` | bool | Radarr Calendar |
| `enableSonarrCalendar` | bool | Sonarr Calendar |
| `mergeRadarrSonarrCalendars` | bool | Merge Radarr and Sonarr Calendars |
| `radarrCalendarShowCinema` | bool | Radarr: Show Cinema Releases |
| `radarrCalendarShowDate` | bool | Radarr: Show Release Date |
| `radarrCalendarShowDigital` | bool | Radarr: Show Digital Releases |
| `radarrCalendarShowPhysical` | bool | Radarr: Show Physical Releases |
| `sonarrCalendarShowDate` | bool | Sonarr: Show Air Date |
| `sonarrCalendarShowEpisodeInfo` | bool | Show episode numbers and titles on Sonarr calendar entries |
| `radarrCalendarHideDownloaded` | bool | Radarr: Hide Movies Already on the Server |
| `sonarrCalendarHideDownloaded` | bool | Sonarr: Hide Episodes Already on the Server |
| `calendarStyle` | string | Calendar Style (agenda, countdown) |
| `calendarWeekStart` | string | Week Starts On (locale, sunday, monday) |
| `calendarScope` | string | What the Calendar Shows (everything, myShows) |
| `calendarShowEpisodes`, `calendarShowMovies` | bool | Show episodes and movies on the Calendar |
| `calendarLibraryIds` | list | Only titles in, or headed for, these libraries. Empty means every library |
| `calendarIncludeUnmonitored` | bool | Also list what Sonarr and Radarr aren't monitoring |
| `calendarShowSpecials` | bool | Show Specials |
| `calendarShowBadges` | bool | Show Badges |
| `calendarColorBy` | string | Color By (type, status) |
| `calendarImageType` | string | Calendar Image Type (poster, thumb) |
| `calendarSpoilerSafe` | bool | Spoiler Safe |
| `calendarSelectAction` | string | When a Title Is Picked (details, play) |
| `calendarRequestButton` | bool | Show Request Button |
| `calendarReminders` | bool | Show Remind Me Button, which lets phones get a notification when an episode or movie lands in the library |
| `calendarRowSeeAll` | bool | See All on Upcoming Rows |
| `showNextAirDate` | bool | Show a series' next air date at the end of an episode |

### Discovery rows

The admin page has no defaults for these, or for `seasonalRowEnabled`, `enableRadarrCalendar` and `enableSonarrCalendar`, since the apps offer each row whenever the server can fill it.

| Setting | Type | Description |
|---------|------|-------------|
| `imdbLowestRatedMoviesEnabled` | bool | IMDb Lowest Rated Movies |
| `imdbMostPopularMoviesEnabled` | bool | IMDb Most Popular Movies |
| `imdbMostPopularTvShowsEnabled` | bool | IMDb Most Popular TV Shows |
| `imdbTop250MoviesEnabled` | bool | IMDb Top 250 Movies |
| `imdbTop250TvShowsEnabled` | bool | IMDb Top 250 TV Shows |
| `tmdbAiringTodayTvEnabled` | bool | TMDB Airing Today |
| `tmdbNowPlayingMoviesEnabled` | bool | TMDB Now Playing Movies |
| `tmdbOnTheAirTvEnabled` | bool | TMDB On The Air |
| `tmdbPopularMoviesEnabled` | bool | TMDB Popular Movies |
| `tmdbPopularTvEnabled` | bool | TMDB Popular TV |
| `tmdbTopRatedMoviesEnabled` | bool | TMDB Top Rated Movies |
| `tmdbTopRatedTvEnabled` | bool | TMDB Top Rated TV |
| `tmdbTrendingAllWeeklyEnabled` | bool | TMDB Trending This Week |
| `tmdbTrendingMovieDailyEnabled` | bool | TMDB Trending Movies Today |
| `tmdbTrendingMovieWeeklyEnabled` | bool | TMDB Trending Movies This Week |
| `tmdbTrendingTvDailyEnabled` | bool | TMDB Trending TV Today |
| `tmdbTrendingTvWeeklyEnabled` | bool | TMDB Trending TV This Week |
| `tmdbUpcomingMoviesEnabled` | bool | TMDB Upcoming Movies |
| `mdblistWatchingNowEnabled` | bool | Watching on MDBList |

### Player time labels

Six slots around the playback progress bar, plus one for the music player. Each takes the name of what it shows, or nothing to leave the slot empty.

| Setting | Type | Description |
|---------|------|-------------|
| `playbackTimeAboveLeft`, `playbackTimeAboveCenter`, `playbackTimeAboveRight` | string | Slots above the progress bar |
| `playbackTimeBelowLeft`, `playbackTimeBelowCenter`, `playbackTimeBelowRight` | string | Slots below the progress bar |
| `musicPlaybackTimeDisplay` | string | The equivalent slot in the music player |

> **Note:** sensitive values like `mdblistApiKey` are stored on the server per user.

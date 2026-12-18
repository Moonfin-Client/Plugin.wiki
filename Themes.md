# Themes

Moonbase includes a theme editor and lets admins host custom themes on the server so every Moonfin client can use them. Anyone can also share a theme through the Theme Store, the community catalog every app can browse.

Since Moonfin 3.2 a theme is more than a color palette. A version 2 theme can set:

- **Colors**, including a second accent color.
- **Look flags**: accent colored titles, Neon Pulse's glowing edges, outlined info panels, text glow, and the pixel and glass looks. The built-in themes are made from these same flags, so "Neon Pulse but purple" is a theme anyone can build.
- **Fonts**: a title font and a body font, from the five every app ships.
- **Nav surfaces**: whether the top bar, sidebar and bottom bar are solid, translucent, transparent or glass, with an optional border line. Transparent clears the top bars and back buttons, while sidebars, drawers and the phone bottom bar keep their own backing so they stay readable.
- **Card focus**: how much a focused card grows, and whether it gets a ring or a glow. With a ring, some cards that already glowed before 3.2, like music cards, keep their glow.
- **Layout picks**: the nav bar position and style, the details, home rows, library, music, book and calendar styles, the media bar, backdrops, blur and poster size. These are picks from the styles the apps already have, and the app asks before it uses them.
- **Screen layouts**: the details page, a person's page and Home's media bar laid out piece by piece. A media bar layout can also start from the Moonfin, MakD, Aya or Banner bar and move its parts around. The app asks before it uses these too.

A theme only changes how things look. It never hides sections or other content. Outside the screens it lays out, it never changes how the remote moves focus either.

Every field, with its type, allowed values and default, is on [Theme Authoring](Theme-Authoring). The format's own spec is [SCHEMA.md](https://github.com/Moonfin-Client/Themes/blob/main/SCHEMA.md), which every Moonfin validator and app follows.

## Picking a theme as a user

You don't need the editor to change how Moonfin looks. In any Moonfin app open Settings > Appearance:

- **App Theme** switches between the built-in looks (Moonfin, Neon Pulse, Glass, 8-Bit Hero) and any custom theme your server admin has uploaded. On Core, themes you saved from the Theme Store are in this list too, and on Roku every Theme Store theme is, marked Community.
- **Theme Store** lists community themes you can save and apply, with each theme's main colors shown before you save it.
- **Focus Border Color** (Core and Smart-TV) set to **Theme Default** follows the theme's own focus color. Picking a custom theme sets it to Theme Default, and picking a built-in sets that theme's color, like Neon Pulse's magenta.
- **OLED Mode** darkens backgrounds on top of whichever theme is active. Vivid makes them true black, and Subtle gets close.

Your choice syncs to your other devices through Moonbase. If a device can't find the theme you picked, for example because it was removed from the server, it looks for it on the server and in the Theme Store, and otherwise shows the last built-in theme you picked. It never clears your choice.

### Trying a theme first

**Preview** draws a theme without saving it. **Keep** picks it, and **Revert** or Back puts your own theme back.

- On Smart-TV every theme in App Theme but the current one has a Preview button, and so does each Theme Store theme you haven't saved yet.
- On Core, the theme picker and the Theme Store both offer Preview.
- On Roku, Preview is a row under App Theme. Choose a theme from its list to try the theme's colors and fonts.

### Themes with their own layout

When you pick a theme that comes with layout picks, the app asks first: "*Theme name* has its own layout. Use its layout on this device too?" It lists the settings the theme would change, and it doesn't ask at all when nothing would change.

- **Use its layout** changes those settings and keeps a copy of what they were.
- **Keep mine**, or Back, leaves your settings alone. You still get the theme's colors and looks.
- **Restore my previous layout** shows up under App Theme once you've said yes. It puts back the settings the theme changed.

A few things worth knowing:

- The layout settings are ordinary synced settings, so the change reaches your other devices on the same sync profile. Smart-TV and Roku use the TV profile, so a pick on one TV changes the layout on your other TVs but not on your phone.
- The copy that Restore uses stays on the device where you said yes and never syncs. It holds the last layout a theme replaced.
- Syncing, starting the app and your server refreshing its themes never change your layout settings. The question only comes up when you pick a theme yourself.
- Each app skips the layout values it doesn't have. See [What each app draws](#what-each-app-draws).

#### Screen layouts

A theme that lays out whole screens adds them to the same question, as **Details Page Layout**, **Person Page Layout** or **Media Bar Layout**. Core lists only the details page and the media bar there, though it uses a person layout too.

- Saying yes turns on **Use the Theme's Layout**. There are two of these switches, one next to the details style setting for the details and person pages, and one next to Media Bar Style. Each shows while the theme has a layout for it, and yes turns on the ones the theme can use.
- Both switches cover every theme. They stay on the device and never sync, since only apps that read screen layouts know what they mean.
- If a switch is already on and you pick a theme that lays the screen out differently, the app asks again. **Keep mine** then turns that switch off, so your own style comes back. On Roku, the switch also turns off when you pick such a theme on another device, or when the theme you use is updated to lay the screen out differently.
- While it's on, a theme's media bar layout draws in place of the Media Bar Style you picked, unless you picked Off.
- **Restore my previous layout** puts back any switch your answer changed, along with your settings. It also shows up when **Keep mine** turned a switch off.
- Kids Mode never uses a theme's screen layouts.

## Version 1 and version 2

- **Version 1** is a color palette with borders, text glow, a nav color cycle, a font, and the glass, pixel and transparent navbar flags. Version 1 themes stay valid, and every 3.2 app reads them.
- **Version 2** adds everything listed at the top of this page. It doesn't remove or change anything from version 1. A theme says which one it is with `schemaVersion`, and the editor exports version 2.

3.1 apps refuse anything newer than version 1, so servers and the Theme Store hand them a version 1 copy of each version 2 theme. They show it with its colors and skip everything version 2 added. 3.2 apps always get the full theme.

Mixing 3.1 and 3.2 apps on one account works, with a few limits:

- A 3.1 Core device can still clear a Theme Store pick it can't find. Updating it to 3.2 stops that.
- 3.1 Roku draws a white focus ring for a custom theme picked on another TV, since it doesn't know Theme Default.
- Uploading a version 2 theme needs Moonbase 3.2. Older plugins refuse it, including themes exported from the editor on moonfin.io.

## The theme editor

The same editor is in two places:

- On your server, served by Moonbase: `https://your-server-host/Moonfin/Web/theme/`
- On the web, with nothing to install: [moonfin.io/theme-editor](https://moonfin.io/theme-editor)

Open it in a desktop browser. The editor has five sections down its left side, **Colors**, **Looks**, **Styles**, **Arrange** and **Review**, and you can visit them in any order. The preview on the right redraws with every change.

The bar along the top holds the theme's name, **Undo** and **Redo** (Ctrl+Z and Ctrl+Shift+Z), **Start over**, **Import** for a theme file you already have, and **Export**.

### Colors

- **A base to start from:** Moonfin, Neon Pulse, Glass or 8-bit Hero, any theme in the Theme Store, or **Random colors**. Starting from a base takes its colors and looks, and keeps the name and id you've given your theme.
- **Main colors:** Background, Panels, Accent, Second accent, Text and Buttons. Every color that matched one of these moves with it, so six picks recolor the whole theme. Second accent follows the accent until you pick one, and **Same as accent** puts it back. Contrast warnings show next to the color they're about.
- **Every color** below lists all of them by name, from the background down to the book colors, for when you want to set one on its own.
- **Reset to** the base puts the base's colors back.

### Looks

- **Title font** and **Body font**, from the five fonts every app ships. Body font can also be **Same as titles**.
- **Finishing touches:** Accent titles, Edge glow, Outline panels, Text glow, Glass and Pixel corners.
- **Nav surface:** Solid, Translucent, Transparent or Glass.
- **Card focus:** Ring or Glow, and a slider for how much a focused card grows, from 1.00 to 1.15. Cards only grow for viewers who have card focus expansion on.
- **Borders, glows and more** below has every border, corner, focus glow and text glow setting, and the nav color cycle.

### Styles

Styles suggests layout picks for people who use the theme. **Applies to** switches between **Global**, **TV**, **Desktop** and **Phone**:

- **Global** is for every device. Each pick starts as "Leave it to the viewer".
- **TV**, **Desktop** and **Phone** add picks for one kind of device on top of Global's. Each pick starts as "Same as Global". Phone covers phones and tablets.
- A short note under a pick says where an app skips it, such as the bottom bar style, which only Moonfin on phones and tablets draws.
- **Clear Global's picks**, or the same button for the device you're on, removes that device's picks.

### Arrange

Arrange lays out Home's media bar, the details page and a person's page piece by piece.

- **Which device:** Global, TV, Desktop and Phone sit along the top of the board. Each one says whether it has its own layout, uses Global's, or has none. A device without its own layout uses Global's as it is, and **Use Global's instead** takes a device's own layout away.
- **Which screen and view:** Media bar, Details or Person, shown as a **Wireframe** or **Live** in the real app, where the pieces are outlined. In Live, picking TV, Desktop or Phone switches the preview to that device too.
- **Start from...** fills the board with a ready layout you can then change:
  - Media bar: **Moonfin**, **MakD**, **Aya** and **Banner**, which are the app's own four bars written as layouts with their look, and **Logo on the start side**, **Centered** and **Card on the start side**.
  - Details: **Stacked**, **Poster beside**, **Hero banner**, **Poster on the right**, **Rows in a grid** and **Rows side by side**.
  - Person: **Photo beside**, **Hero banner** and **Stacked**.
  - On Global, the Moonfin bar also gives Phone its own phone version, since Moonfin puts things differently on phones. A layout you made yourself on Phone is left alone.
- **Pieces you can show** lists everything the screen has, each tagged with where it is: on the page or bar, needed, at the edges, or added at the end. Drag a piece onto the board, or pick it and use **Move with the keyboard**.
- **Boxes that hold pieces:** Stack, Side by side, Grid, Scrolling row and Layers.
- **Options:** pick a piece or a box and its options show on the right.
  - A piece: where it sits, its share of a row, and its own options, such as how the backdrop is darkened, which picture it uses (Backdrop, Thumbnail or Banner) and which part stays in view, the slide dots' style (Dots or Bars) and the arrows' style (One at each side or Side by side).
  - A box: the kind of box, the space between its pieces, a card behind it, a grid's columns, a scrolling row's item width and a Layers box's height.
- **The media bar** also has **Show the media bar**, **Bar height**, **Peek Home Rows** (not on Phone) and **Look**: Its own, Moonfin, MakD, Aya or Banner. Under a look, each piece draws the way that bar draws it, and the slide dots default to that bar's own marks.
- **How this layout fits the rules** checks the layout against the same rules the apps use and explains any problem in plain words. A move that would break a rule doesn't happen, and a note says why.
- **Layout as JSON** shows the layout as text you can edit by hand. [Theme Authoring](Theme-Authoring#screen-layouts) explains every key.
- **Reset layout** clears the device's own layout.
- **Quick colors and looks** keeps the main colors and finishing touches at hand while you arrange.

### Review

Give the theme a **Name** and an **ID**, and if you like a **Description** and your name as **Author**. The id is what the apps store, so pick it once and keep it. It takes 2 to 40 lowercase letters, numbers, `_` and `-`, and the built-in ids are taken.

The checks list the contrast pairs, whether the background is dark enough, whether the fonts are ones Moonfin ships, and anything that has to be fixed before export. Export works with warnings, but the Theme Store refuses a theme with any. **Export JSON** downloads the file. Hand it to your server admin, upload it yourself if that's you, or share it in the Theme Store.

### The preview

**The preview is the real Moonfin Web app,** drawing your theme as you edit it:
- The tabs open Home, movie and series details, a person, the movie, music and book libraries, the player, Search, Live TV, Settings, Seerr and the calendar.
- **Profile** switches between TV, Desktop and Phone.
- **Try** controls under the preview put any details, library, media bar or nav style on the screen you're looking at. They change only the preview, and only Styles saves picks into the theme. The theme's own picks and layouts apply while **Use this theme's layout** is on.
- **Content** switches between a sample library of open movies and your own library. Your library shows when the same browser is signed in to Moonfin Web on that server. The editor on moonfin.io always uses the sample library. The preview only reads from your server. It never plays anything, never changes your settings and never saves anything in the browser.

The editor keeps your work as a draft in the browser and brings it back when you return, with **Undo** if you'd rather start fresh. **Start over** clears it. Imported themes keep any fields the editor doesn't know about when you export them again.

## Warnings

Some themes are valid but hard to use. These get a warning rather than an error:

- **Contrast.** Body text needs 4.5:1 against the background and against surfaces. Text on the accent color and on buttons, and the focus border against the background, need 3:1. See-through colors are checked as they'd look over the background.
- **Light background.** A pale background. Light themes aren't supported yet, and parts of the apps would draw white text on one.
- **Fonts.** A font or body font that isn't one of the five every app ships.

Warnings never stop a server from taking a theme. The editor shows them as you work, and the upload result lists them. The Theme Store is stricter, as the next section explains. The built-in themes are exempt.

## Sharing a theme in the Theme Store

The Theme Store reads its themes from the [Moonfin-Client/Themes](https://github.com/Moonfin-Client/Themes) repo.

1. Build your theme in the editor and use **Export JSON**.
2. Add the file to the repo as `themes/<your-id>.theme.json`.
3. Run `node scripts/generate-index.mjs` from the repo root if you have Node, and include what it changes. Without Node, skip this step and a maintainer will run it before merging.
4. Open a pull request. The **Validate themes** check runs on it, and a comment on the pull request names anything that needs fixing.

What the check looks at:

- **Errors**, the same ones a server refuses.
- **Warnings.** A new theme, or a change to one already in the catalog, fails on any warning.
- **Grandfathered themes.** Catalog themes that already had warnings when the check began are listed in `scripts/warning-grandfather.json`, by id and file hash. They keep passing as they are, but once their file changes, its warnings have to be fixed in the same pull request.
- **Fixtures.** `fixtures/` holds the shared test themes that every validator and app runs: `good/` must pass, `bad/` must fail on the field its `.expect.json` names, and `warn/` must pass with a warning. They make handy examples too. `fixtures/good/fixture_v2_maximal.theme.json` sets every version 2 field. You only need to touch them when the format itself changes.
- **The catalog files.** `index.json`, `index-v2.json` and the copies in `v1/` have to match `themes/`.

3.2 apps read `index-v2.json`, which also carries each theme's main colors and author. 3.1 apps read `index.json`, which points at the version 1 copies.

## Uploading a custom theme

1. Open the Moonbase plugin page on your server dashboard (Jellyfin: Dashboard > Plugins > My Plugins > Moonbase. Emby: Dashboard > Plugins > Moonbase) and open the **Themes** tab.
2. Under **Uploaded Themes**, upload your exported theme JSON.
3. The server validates it against the theme schema and stores it with metadata (display name, checksum, uploader, and upload time).

Version 2 themes need Moonbase 3.2. Older plugin versions refuse them.

An uploaded theme can also be your users' default: pick it under **Uploaded** in User defaults > Appearance > App Theme. A built-in default is saved in a way every app reads, 3.1 apps included.

Uploaded themes are validated server-side, so a malformed theme is rejected rather than shipped to clients. Optional fields are checked too. A theme can leave one out, but if it's there with the wrong kind of value, for example text in `isGlass` instead of true or false, or something other than a color in `colors.card`, the upload is refused with an error naming that field. A theme with warnings is still saved, and the result lists them under *Uploaded "My Theme", with warnings. Apps still load it.*

### Reserved ids

`moonfin`, `neon_pulse`, `glass` and `8bit_hero` belong to the built-in themes, and uploads that use them are refused. `glass` and `8bit_hero` joined the list in 3.2, so a server might already hold an older upload under one of them. The Themes tab flags it: apps load the built-in theme instead, and it can't be picked as the default. Delete it and upload it again under another id.

## Using a custom theme

Once a theme is uploaded, clients can pick it from the Settings menu in any Moonfin client. The selection is stored per user as the `customThemeId` setting and syncs across your devices like any other setting. See [Settings Sync](Settings-Sync).

## How themes reach clients

Clients connected to the live events stream get a `themesChanged` event whenever a theme is uploaded or removed, so new themes appear without a restart. 3.2 apps ask for themes with `?schemaVersion=2` and get the file as it was uploaded. Without it, the server answers with the version 1 copy that 3.1 apps read. The relevant endpoints are listed under [API Reference](API-Reference#media-bar-genres-and-themes), and where the files live is under [Data Locations](Data-Locations).

## What each app draws

Not every app has a place for every field. An app that can't draw a value skips it, and the rest of the theme still applies.

- **Core** is the app for phones, tablets, desktops, Android TV, Fire TV, Apple TV and the web.
- **Smart-TV** is the app for LG webOS, Samsung Tizen, Fire TV on Vega OS and Xbox. It draws themes the same way on each of them, though slower TVs skip a few effects, such as MakD's slow zoom and Banner's blurred art.
- **Roku** is the app for Roku TVs and players.

### Colors and looks

| Field | Core | Smart-TV | Roku |
|---|---|---|---|
| Accent Titles | Details titles in Classic, Modern and Spotlight, card, game and cast names, dialog titles, and detail buttons, which alternate with the secondary accent. Home and search row headings, Settings headings and titles in the other details styles keep the text color | Library, genre, game and recording titles, dialog titles, the media bar title in the Moonfin bar and theme layouts, details titles in Modern and Spotlight, and Home card captions. Settings titles, Home row headings and titles in the other details styles keep the text color | The Settings title bar and Home row headings |
| Secondary accent | With Accent Titles: card subtitles, the clock and every other detail button. With Edge Glow: the sidebar's glow on phones and tablets, and the outlines on now playing, Next Up cards and the current season or episode | With Accent Titles: the lines under titles and the clock on the Classic bars. With Edge Glow: the mini player edge, the sidebar glow and library toolbar labels | The small line under the Watching on MDBList and calendar row headings, with Accent Titles on |
| Edge Glow | The Classic top pill, the Classic sidebar edge and the phone bottom bar, plus outlines on the now playing pill, Next Up cards and detail badges. Never on the focused card, and the Tabline, Atlas, Reel and Mosaic bars skip it | The nav pill, the open sidebar, the mini player edge, the dots in the Moonfin media bar and theme layouts, Classic details, the Modern and Spotlight info chips, and library, genre and game system cards. Home row cards and the Atlas, Tabline, Reel and Mosaic bars skip it | Settings cards, the classic sidebar edge and the Atlas bottom line |
| Outline Panels | The metadata panel and its chips get an accent outline on Classic, Stage, Premiere and theme layouts. Classic's buttons, and episode cards on Classic and Modern, drop their tint without an outline | The facts panel gets an accent outline on Classic, Stage, Premiere and theme layouts, and so do its chips on all but Classic. Classic's buttons, tiles and episode cards drop their tint without an outline | The Classic metadata panel, Minimalist episode cards and extras cards are outlined in the theme's card border color, and detail buttons in its chip border color |
| Text Glow | Most titles and headings, with every glow in the list. Modern's title gets one accent glow, and titles in Minimalist, Stage, Premiere, Quick Look, Frost and Marquee skip it. Card text and a few other spots keep their own shadow | Library, genre, game and recording titles, Classic details titles and the clock on the Classic bars get a set accent glow. Settings, picker and checklist titles, and the media bar title in the Moonfin bar and theme layouts, use the theme's own glow. Other details styles skip it | The Settings title bar and the title on details pages, drawn as offset copies of the first glow since Roku can't blur |
| Pixel Look | Square corners and pixel bevels | Square corners, without the pixel bevels | Square shapes in Settings, and square cards |
| Glass Look | Real blur on iOS, macOS, Android phones and tablets, Windows, Linux and Apple TV. A sheen with no blur on the web, on Android TV and Fire TV unless Glass Quality is Full, and anywhere Glass Quality is Reduced | No blur on any TV. The nav pill and mini player get a light frosted fill and a hairline, and dialogs get rounder corners | No blur. A sheen with a tint, a hairline and a top highlight on the classic top pill and the Settings dialogs |
| Fonts | All five. Press Start 2P shrinks all text to 0.6 scale, except on the clean settings screens. An unknown body font falls back to the title font, and other unknown names to the app's font | All five. The title font reaches only some titles, and Press Start 2P is drawn at 0.6 scale in Settings and at full size elsewhere | All but Rajdhani. Roboto is Roku's system font. Large text uses the title font and the rest uses the body font, while Home row headings and the rows in Settings keep the system font. Rajdhani body text takes the title font instead |
| Nav Surface | Only the Classic top pill and back buttons follow it fully: Solid is the navbar color at the navbar opacity, Translucent is 70% of that, Transparent has no fill, and Glass draws a glass pane. The Classic sidebar and the phone bottom bar keep a backing under Transparent. Tabline and Atlas keep their own bar, and Reel and Mosaic keep their fill. With the Apple interface style the bottom bar is always glass, except on pixel themes, and a glass theme draws glass on the pill and sidebar whatever this says | The top pill, Atlas bar and mini player in full. The sidebar drawer, Tabline, Reel and Mosaic keep their own fill for Solid and Transparent, Translucent draws it at 70%, and Glass lightens it a little | Translucent is 70% on every bar and rail. Transparent clears the classic pill, the Atlas bar and the Tabline backing, while the sidebar, Reel and Mosaic keep theirs. Glass draws the sheen on the classic pill |
| Nav Border | The Classic top pill, the Classic sidebar's right edge, the bottom bar and the left edge of the Settings panel. On the nav bars, Edge Glow's accent edge takes its place and pixel themes skip it. So do back buttons, and a glass theme's pill and sidebar | The top pill, and the Atlas line in its color | The classic pill, and the Atlas line in its color. Skipped under glass, and Edge Glow's accent replaces the Atlas line |
| Nav color cycle | Icons on the Classic and Atlas top bars, the Classic sidebar and the phone bottom bar | The classic top pill and the classic sidebar | Icons on the classic top pill |
| Card Focus Scale | Media cards in Classic Home rows, most details rows, library grids and Seerr posters, plus music, book and game cards, grid buttons and genre cards. Modern and Carousel rows widen the card instead, Nouveau's cards don't grow, and the Classic music library and Seerr request cards keep their own | Classic Home rows, Watching Now, library rows and tiles, and music and book cards. Modern and Carousel cards widen instead, details rows don't grow, and Favorites, genre, game, search and Seerr cards keep their own | Classic rows on Home and Seerr Discover, library grids, Favorites and Seerr's genre browse. Modern and Carousel rows open a wide card instead |
| Card Focus Effect: Glow | Every focused media card and game card, in rows too, except Nouveau's own cards. Grid buttons glow whenever the theme has a glow. Genre cards always glow, in the accent color if the theme has none, and so do Classic music library cards unless Edge Glow is on | Home cards, the Modern and Carousel row ring, library tiles, and poster cards on Modern, Marquee, Classic and Spotlight details. Music and book cards use the theme's glow with either effect | Home cards while they grow, and library grid cards. Only the first glow's color is used, as a soft glow |
| Card corners and focus ring | Card Radius as one number or four corners. Media cards draw the ring at the focus border width, at least 3 px | Home's cards and the details cards that share their look take all four corners, and draw the focus ring a third thicker than the focus border width, at least 4 px. Music and book cards use the top left corner. Library, Favorites, search, genre, game and Seerr cards keep their own corners and ring width | Card Radius 2 or less, or a pixel theme, gives square art on Home and library cards, with a square ring in Classic rows and library grids. The wide focused card in Modern and Carousel rows stays rounded. Any other radius draws the same rounded cards, and four separate corners are ignored |
| Scrim color | Every details style but Frost, Premiere and Quick Look, plus the home backdrop, search, dialogs, the audiobook player and the photo viewer, each at its own strength. Frost and Premiere fade to the background color, and Quick Look and the video and music players use black | Details pages in Modern, Spotlight, Nouveau, Stage, Minimalist and theme layouts, at the strength Background Opacity sets, and in Classic at a set strength. Frost, Premiere, Quick Look and Marquee fade to the background color instead. Also Home, library and game backdrops, panel dimmers and the media bar's pills | Details pages in every style but Premiere and Quick Look, plus the dimming behind the library sort and Shuffle dialogs |

Selected tabs and chips are filled with the theme's Button Fill (Pressed) color (`buttonActive`). Their labels use On Accent when it has at least 3:1 contrast on that fill, and black or white otherwise, whichever reads better. The built-in themes keep their own label colors. Where it shows:

- **Core:** sliding pill tabs, the Modern details tab bar and Seerr chips on TV. Glass themes and the Apple interface style keep their own fill.
- **Smart-TV:** the tab bars on the Modern, Nouveau and Minimalist details pages. Book and music tabs use the accent, and Frost and Marquee draw their own.
- **Roku:** doesn't draw this color. The picked chips on Seerr's genre browse use the Downloading status color, with the same label rule.

### Layout picks and screen layouts

| | Core | Smart-TV | Roku |
|---|---|---|---|
| Which scope it reads | Phones and tablets read `mobile`, computers `desktop`, and Android TV, Fire TV and Apple TV `tv`. On the web it's `mobile` when the window's shorter side is under 600 px, and `desktop` otherwise. The Interface Layout setting can change which one applies | `tv` | `tv` |
| Layout picks | Everything. The bottom navbar style and the bottom position only apply in the phone and tablet layout, never on the web | Everything but the bottom navbar style. Navbar position takes top and left, and blur is drawn at the nearest step of 5 | Everything but the bottom navbar style and the book library style. Navbar position takes top and left |
| Details, person and media bar layouts | All three, with every box and option | All three, with every box and option | All three, with every box and option |
| A box with a card behind it | The theme's surface at 75% with the card border, blurred where the device can blur, or the theme's glass on a glass theme. In the media bar it takes the Media Bar Overlay Color and Opacity instead, and under the Moonfin look it's Moonfin's info box | A flat fill with the card border and no blur. Under the Moonfin look it's Moonfin's info box, blurred on faster TVs | A rounded fill with no blur and no card border |
| A details backdrop's darkening | Drawn in the scrim color at 55% to 85%, following Details Background Blur, unless the layout turns it off | Drawn in the scrim color at the strength Background Opacity sets | Drawn in the background color rather than the scrim color |
| Media bar arrows | Never on phones and tablets. On TVs and computers they come back when the layout leaves them out. Under Aya and Banner they only show on computers | Shown whenever there are two or more slides, even when the layout leaves them out. Under MakD they only show while the bar has focus. Aya and Banner draw none | Shown, and they come back when the layout leaves them out. Aya and Banner draw none |
| Media bar looks | All four. Banner ignores the backdrop's picture and crop options, Aya ignores the crop, and only the Moonfin look uses the darkening option | All four. Under MakD, Aya and Banner, only the backdrop's picture option applies | All four. Aya and Banner keep their own height, so the layout's height doesn't change them |
| Picking | The layout question, Restore, and Preview with Keep and Revert in the theme picker and the Theme Store | The layout question, Restore, and Preview with Keep and Revert. The Theme Store offers Preview only on themes you haven't saved | The layout question and Restore. Preview is a row under App Theme, since Roku has no Theme Store screen |

Core is the only app with a phone bottom navbar, so it's the only one that uses the bottom navbar style.

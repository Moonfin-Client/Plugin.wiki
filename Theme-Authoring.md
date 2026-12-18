# Theme Authoring

A Moonfin theme is one JSON file. The [theme editor](Themes#the-theme-editor) writes that file for you, so you never have to open it. This page is for when you want to: it lists every field a theme can set, the values each one takes, how the screen layouts work, and what makes a server or the Theme Store refuse a file. What each app does with each field is under [What each app draws](Themes#what-each-app-draws).

New to editing the file by hand? Copy [the complete theme below](#a-complete-theme-to-start-from), find what you want to change under [What to add, and where](#what-to-add-and-where), and then [check and try it](#checking-and-trying-your-file). The rest of the page is the full reference.

The format itself is written down in [SCHEMA.md](https://github.com/Moonfin-Client/Themes/blob/main/SCHEMA.md) in the Themes repo, and every Moonfin validator and app follows it. If this page and SCHEMA.md ever disagree, SCHEMA.md is right.

Good examples to copy from are the [shared test themes](https://github.com/Moonfin-Client/Themes/tree/main/fixtures/good):

- `fixture_v1_minimal.theme.json` has only the required fields.
- `fixture_v2_maximal.theme.json` sets every version 2 field.
- `fixture_v2_screens.theme.json` lays out the details page, a person's page and the media bar.
- `looks_moonfin`, `looks_makd`, `looks_aya` and `looks_banner` are the four built-in media bars written as layouts.

## A complete theme to start from

This is a whole theme with everything that's required and nothing more, apart from the description and author. Save it as `midnight_blue.theme.json`, give it your own `id` and `displayName`, and it's ready to upload. Every optional field on this page gets added to a file like this one.

```json
{
  "schemaVersion": 2,
  "id": "midnight_blue",
  "displayName": "Midnight Blue",
  "description": "Deep blue with a bright blue accent",
  "author": "Your name",

  "colors": {
    "background": "#FF0B1020",
    "onBackground": "#FFE8EDF7",
    "surface": "#FF131A2E",
    "onSurface": "#FFE8EDF7",
    "surfaceVariant": "#FF1C2740",
    "scrim": "#CC000000",
    "accent": "#FF4F9DFF",
    "onAccent": "#FF05080F",
    "buttonNormal": "#FF1C2740",
    "buttonFocused": "#FF4F9DFF",
    "buttonDisabled": "#FF141A2A",
    "buttonActive": "#FF26314D",
    "onButtonNormal": "#FFE8EDF7",
    "onButtonFocused": "#FF05080F",
    "onButtonDisabled": "#FF5B6680",
    "inputBackground": "#FF1C2740",
    "inputFocused": "#FF26314D",
    "inputBorder": "#FF33405C",
    "inputBorderFocused": "#FF4F9DFF",
    "rangeTrack": "#FF33405C",
    "rangeProgress": "#FF4F9DFF",
    "rangeThumb": "#FF4F9DFF",
    "seekbarBuffered": "#80E8EDF7",
    "badgeBackground": "#FF4F9DFF",
    "onBadge": "#FF05080F",
    "badgeUnplayed": "#FF4F9DFF",
    "badgeWatched": "#FF4CAF50",
    "recordingActive": "#FFEF4444",
    "recordingScheduled": "#FFFF9800"
  },

  "semantic": {
    "statusAvailable": "#FF22C55E",
    "statusRequested": "#FF9333EA",
    "statusPending": "#FFEAB308",
    "statusDownloading": "#FF6366F1",
    "mediaTypeBadgeMovie": "#FF3B82F6",
    "mediaTypeBadgeShow": "#FF8B5CF6"
  },

  "book": {
    "background": "#FF0B1020",
    "accent": "#FF4F9DFF",
    "mutedText": "#FF9EDBFF",
    "primaryText": "#FFDCEFFF",
    "sectionTitle": "#FFFFE6C3",
    "divider": "#223E5F82",
    "placeholder": "#FF2C77B7",
    "shadow": "#24000000",
    "gradientTop": "#FF18263D",
    "gradientBottom": "#FF0B1424",
    "inactiveChip": "#556388A8",
    "placeholderPalette": ["#FF1A5C9A", "#FF2E7D32", "#FF6A1B9A", "#FF00695C"]
  },

  "borders": {
    "cardBorder": { "color": "#00000000", "width": 1 },
    "chipBorder": { "color": "#554F9DFF", "width": 1 },
    "focusBorder": { "color": "#FF4F9DFF", "width": 2 },
    "cardRadius": 10,
    "chipRadius": 999,
    "chipBackground": "#1F4F9DFF",
    "focusGlow": []
  }
}
```

A few things hold everywhere in the file:

- **Colors** are `#RRGGBB` or `#AARRGGBB`, with the alpha first. `#CC000000` is black at 80%. Validators take nothing else, so `#RGB` and color names are refused.
- **Field names** are case sensitive. `onBackground` works and `onbackground` doesn't.
- **Order** doesn't matter, as long as each field is inside the right group.
- **Size:** a theme file can be at most 256 KiB.
- **Fields the format doesn't know** are left alone. The editor keeps them when you import a theme and export it again. Files from the editor also have an `exportedByEditorVersion`, which you can ignore or delete.

## What to add, and where

A theme has four required groups, `colors`, `semantic`, `book` and `borders`. Almost everything else is optional and goes at the **top level**, next to `id` and `displayName` and outside those groups.

| To get | Add or change | Where it goes |
|---|---|---|
| Another highlight color | `accent`, `onAccent` and every other color that matches `accent`. See the first mistake below | `colors`, `borders` and `book` |
| Another focus ring | `"focusBorder": { "color": "#FFFFCD75", "width": 3 }` | `borders` |
| A glow around the focused card | `"card": { "focusEffect": "glow" }` | Top level |
| | and a shadow in the list: `"focusGlow": [{ "color": "#994F9DFF", "blurRadius": 12, "spreadRadius": 1, "offsetX": 0, "offsetY": 0 }]` | `borders` |
| Focused cards that grow more or less | `"card": { "focusScale": 1.12 }`, or `1.0` for no growth | Top level |
| Square corners | `"cardRadius": 0` and `"chipRadius": 0` | `borders` |
| The full pixel look | `"isPixel": true` and `"fontFamily": "EightBitHero"` | Top level |
| The glass look | `"isGlass": true` | Top level |
| Titles in the accent color | `"accentTitles": true` | Top level |
| | and, if you like, `"accentSecondary": "#FF00E5FF"` for the lines under them | `colors` |
| Glowing titles | `"textGlow": [{ "color": "#664F9DFF", "blurRadius": 8, "offsetX": 0, "offsetY": 0 }]` | Top level |
| Neon Pulse's glowing edges | `"edgeGlow": true` | Top level |
| Outlined info panels | `"outlinePanels": true` | Top level |
| A clear top bar | `"navSurface": "transparent"` | Top level |
| A line along the nav bar | `"navBorder": { "color": "#664F9DFF", "width": 1 }` | `borders` |
| Nav icons that cycle through colors | `"navColorCycle": ["#FF4F9DFF", "#FF00E5FF"]` | Top level |
| Other fonts | `"fontFamily": "NeonPulseDisplay"` and `"bodyFontFamily": "Roboto"` | Top level |
| A fill of their own for posters and thumbnails | `"card": "#FF161E34"` | `colors` |
| Another color for the darkening over artwork | `scrim` | `colors` |
| A details style to suggest | `"layout": { "global": { "detailScreenStyle": "premiere" } }` | Top level |
| A sidebar on TVs and a top bar everywhere else | `"layout": { "global": { "navbarPosition": "top" }, "tv": { "navbarPosition": "left" } }` | Top level |
| A details page, person page or media bar of your own | `"screens": { ... }`. See [Screen layouts](#screen-layouts) | Top level |

Each of these names can only be in its group once. To use both card options, for example, put them in one object: `"card": { "focusScale": 1.12, "focusEffect": "glow" }`. All layout picks go in one `layout` the same way, and all screens in one `screens`.

### Mistakes that are easy to make

- **Changing only `accent`.** No color follows another one in the file. In the theme above, the focus ring, the focused button, the sliders, the badges and the chips all use the same blue, so search for `4F9DFF` and replace it everywhere. That also catches the see-through ones, like `#554F9DFF`. In the editor, Accent under Main colors moves them all for you, apart from the book colors.
- **A misspelled name.** This isn't an error, because names the format doesn't know are left alone. `edgeGlows`, or a layout key that doesn't exist, passes every check and does nothing. If a field seems to be ignored, check its spelling and its group first.
- **`phone` instead of `mobile`.** The editor says Phone, but the scope in the file is `mobile`.
- **The wrong group.** `focusGlow` and `navBorder` go in `borders`. `textGlow`, `navColorCycle` and `navSurface` go at the top level. `details`, `person` and `mediaBar` go in `screens`.
- **Mixing up the two `card` fields.** `card` inside `colors` is a color, the fill behind posters. `card` at the top level is an object with the focus options.
- **The alpha at the end.** CSS writes half see-through blue as `#4F9DFF80`. Here it's `#804F9DFF`.
- **A glow with nothing to draw.** `"focusEffect": "glow"` needs at least one shadow in `borders.focusGlow`.
- **Quotes around true, false or a number.** `"edgeGlow": "true"` is refused. It has to be `"edgeGlow": true`.
- **Comments or a comma after the last item.** JSON allows neither, and either one makes the whole file invalid.

## Checking and trying your file

1. **Import it into the [theme editor](Themes#the-theme-editor).** Import only takes a complete, valid theme. Anything else is refused with a list of everything there is to fix, and what you had open stays as it was. Once it's in, the preview draws it in the real app, and Review lists its [warnings](#warnings).
2. **Upload it** under the Themes tab of the Moonbase page with **Choose JSON File** and **Upload Theme**. The server runs the same checks and lists what's wrong.
3. **Change it and upload it again** with the same `id`. The new file replaces the old one. If an app still shows the old version, close it and open it again.

A few things to know while you try out a layout:

- **Layout picks** only apply when someone picks the theme, so pick it again under App Theme after you change `layout`.
- **Screen layouts** change along with the theme on Moonfin and Smart-TV while **Use the Theme's Layout** is on. Roku turns that switch off when the new version lays a screen out differently. Turn it back on, or pick the theme again.

### Reading an error

An error starts with the path to the field it's about, from the top level down:

| Error | What it means |
|---|---|
| `colors.accent is required` | `accent` is missing from `colors` |
| `edgeGlow must be true or false` | `edgeGlow` at the top level has something else in it, such as text in quotes |
| `borders.focusGlow[0].offsetX is required` | The first shadow in `focusGlow` has no `offsetX`. Lists count from 0 |
| `screens.details.tv.children[1].block "casts" is not a block this screen has` | In the details layout for TVs, the second item in the top box is a block called `casts`, which doesn't exist. The block is `cast` |
| `Invalid JSON body` from the server, or `The file isn't valid JSON` in the editor | Something breaks the JSON itself, often a missing quote, a missing comma or one comma too many. The editor adds where the reading stopped |

If you have Node, you can check a file without a browser too. Clone the [Themes repo](https://github.com/Moonfin-Client/Themes), save your theme as `themes/<your-id>.theme.json` and run `node scripts/validate-themes.mjs` from the repo root. It checks every theme in the folder, and counts a warning in a new one as a failure, as the Theme Store does.

## Top-level fields

Fields marked v2 are new in version 2. Everything else has been there since version 1.

| Field | Type | Required | Default | What it does |
|---|---|---|---|---|
| `schemaVersion` | `1` or `2` | No | `1` | Which version of the format the file uses. The editor exports `2`. |
| `id` | text | Yes | | 2 to 40 lowercase letters, numbers, `_` or `-`. The apps store the id, so keep it the same once a theme is out. `moonfin`, `neon_pulse`, `glass` and `8bit_hero` belong to the built-in themes. |
| `displayName` | text | Yes | | The name people see. It can't be empty. |
| `description` | text | No | | A line about the theme. |
| `author` | text | No | | Your name, up to 80 characters. The Theme Store copies it into its catalog. |
| `colors` | object | Yes | | The main colors. See [Colors](#colors). |
| `semantic` | object | Yes | | Status and badge colors. See [Status colors](#status-colors). |
| `book` | object | Yes | | Colors for book screens. See [Book colors](#book-colors). |
| `borders` | object | Yes | | Borders, corners and the focus glow. See [Borders and glows](#borders-and-glows). |
| `textGlow` | list of up to 8 shadows | No | none | Glow behind titles and headings. |
| `navColorCycle` | list of up to 16 colors | No | none | Colors the nav icons cycle through. |
| `fontFamily` | font name | No | the app's font | The title font, and the font for all text when `bodyFontFamily` isn't set. See [Fonts](#fonts). |
| `bodyFontFamily` (v2) | font name | No | `fontFamily` | The font for body text. |
| `accentTitles` (v2), `edgeGlow` (v2), `outlinePanels` (v2), `isGlass`, `isPixel`, `transparentNavbarSurface` | true or false | No | false | The look flags. See [Look flags](#look-flags). |
| `navSurface` (v2) | `solid`, `translucent`, `transparent` or `glass` | No | `solid` | How the nav bars are filled. See [Nav surface](#nav-surface). |
| `card` (v2) | object | No | | How a focused card grows and glows. See [Card focus](#card-focus). |
| `layout` (v2) | object | No | | Picks from the styles the apps already have. See [Layout picks](#layout-picks). |
| `screens` (v2) | object | No | | Layouts for whole screens. See [Screen layouts](#screen-layouts). |

`displayName`, `description` and `author` can't hold script tags.

## Colors

All 29 of these are required. The editor's name for each one is in the second column.

| Key | Editor name | What it colors |
|---|---|---|
| `background` | App Background | Behind every screen |
| `onBackground` | Text on App Background | Text and icons on the background |
| `surface` | Card/Panel Surface | Cards, rails and panels |
| `onSurface` | Text on Surface | Text and icons on cards and panels |
| `surfaceVariant` | Alternate Surface | A second panel shade |
| `scrim` | Overlay Scrim | Every darkening drawn over artwork, detail backdrops included. Each spot sets its own strength, so mostly only the color counts |
| `accent` | Accent Color | Highlights, progress, focus and badges |
| `onAccent` | Text on Accent | Text and icons on the accent |
| `buttonNormal` | Button Fill (Normal) | Buttons that aren't focused |
| `buttonFocused` | Button Fill (Focused) | The focused button |
| `buttonDisabled` | Button Fill (Disabled) | Buttons that can't be used right now |
| `buttonActive` | Button Fill (Pressed) | Selected tabs and chips. Their labels use `onAccent` when it has at least 3:1 contrast on this color, and black or white otherwise, whichever reads better |
| `onButtonNormal` | Button Text (Normal) | Text on normal buttons |
| `onButtonFocused` | Button Text (Focused) | Text on the focused button |
| `onButtonDisabled` | Button Text (Disabled) | Text on disabled buttons |
| `inputBackground` | Input Fill (Normal) | Text fields |
| `inputFocused` | Input Fill (Focused) | The focused text field |
| `inputBorder` | Input Border (Normal) | Text field borders |
| `inputBorderFocused` | Input Border (Focused) | The focused text field's border |
| `rangeTrack` | Slider Background Track | The empty part of sliders |
| `rangeProgress` | Slider Filled Progress | The filled part of sliders and the seek bar |
| `rangeThumb` | Slider Handle (Knob) | The handle you drag |
| `seekbarBuffered` | Seekbar Buffered Segment | The part of the seek bar that's loaded ahead |
| `badgeBackground` | Badge Fill | Badges |
| `onBadge` | Badge Text | Text on badges |
| `badgeUnplayed` | Unplayed Indicator | The unplayed marker |
| `badgeWatched` | Watched Indicator | The watched check |
| `recordingActive` | Recording (Live) | A recording in progress |
| `recordingScheduled` | Recording (Scheduled) | A scheduled recording |

These three are optional:

| Key | Editor name | Without it |
|---|---|---|
| `accentSecondary` (v2) | Secondary Accent | It follows `accent`. It's a second highlight color, like the cyan next to Neon Pulse's pink. With Accent Titles on, the lines under titles use it |
| `card` | Card Fill | The apps use their own card fill |
| `error` | Error Color | The apps use their own error color |

### Status colors

`semantic` holds these, all required: `statusAvailable`, `statusRequested`, `statusPending`, `statusDownloading`, `mediaTypeBadgeMovie` and `mediaTypeBadgeShow`. They color Seerr's request states and the movie and series badges. `statusError` is optional, for failed requests and downloads.

### Book colors

`book` holds 11 required colors: `background`, `accent`, `mutedText`, `primaryText`, `sectionTitle`, `divider`, `placeholder`, `shadow`, `gradientTop`, `gradientBottom` and `inactiveChip`. It also needs `placeholderPalette`, a list of 1 to 16 colors that books without a cover are drawn in. Roku has no book screens, and the other apps don't use every key, but all of them have to be there for the theme to pass.

## Borders and glows

Everything in `borders` is required except `navBorder`.

| Key | Type | What it is |
|---|---|---|
| `cardBorder` | `{ "color", "width" }` | The line around cards |
| `chipBorder` | `{ "color", "width" }` | The line around chips |
| `focusBorder` | `{ "color", "width" }` | The focus ring. A user's Focus Border Color set to Theme Default follows this color |
| `cardRadius` | number, or `{ "topLeft", "topRight", "bottomLeft", "bottomRight" }` | Card corners |
| `chipRadius` | number, or the same four corners | Chip corners. `999` makes a pill |
| `chipBackground` | color | The chip fill |
| `navBorder` | `{ "color", "width" }`, or `null` | An optional line along the nav bars |
| `focusGlow` | list of up to 8 shadows | The glow around a focused card. An empty list `[]` means no glow |

Widths go from 0 to 16 and corner sizes from 0 to 9999. A border always needs both its `color` and its `width`, and corners written one by one need all four. For no border at all, use a see-through color like `#00000000`.

A shadow, in `focusGlow` or `textGlow`, looks like this:

```json
{ "color": "#99FF2BD6", "blurRadius": 12, "spreadRadius": 0, "offsetX": 0, "offsetY": 0 }
```

| Key | Required | Range | Notes |
|---|---|---|---|
| `color` | Yes | color | |
| `blurRadius` | Yes | 0 to 64 | How soft it is |
| `spreadRadius` | In `focusGlow` | -32 to 32 | How far it grows. In `textGlow` it has to be 0 or left out |
| `offsetX`, `offsetY` | Yes | -500 to 500 | How far it's shifted. Use 0 for an even glow |

## Fonts

`fontFamily` and `bodyFontFamily` take one of these names:

| Name | Font |
|---|---|
| `Roboto` | Roboto. Roku draws its own system font for it |
| `ArchivoNarrow` | Archivo Narrow |
| `NeonPulseDisplay` | Orbitron |
| `NeonPulseBody` | Rajdhani. Roku doesn't have it and uses the theme's `fontFamily` instead |
| `EightBitHero` | Press Start 2P, drawn at 0.6 scale |

Any other name passes with a warning, and the apps draw their default font instead.

## Look flags

| Flag | What it does |
|---|---|
| `accentTitles` (v2) | Screen titles and row headings use `accent`, and the lines under titles use `accentSecondary` |
| `edgeGlow` (v2) | Nav bars, rails, panels and the focused card get a 1 px accent edge with a soft accent glow. This is Neon Pulse's look |
| `outlinePanels` (v2) | Info panels that normally have a light tint get a clear fill and a 1 px accent outline instead |
| `isGlass` | The glass look. It blurs where the device can, and draws a sheen where it can't |
| `isPixel` | Square corners and pixel bevels |
| `transparentNavbarSurface` | The version 1 way to ask for clear nav bars. Apps only read it when `navSurface` is missing, and then it counts as `transparent` |

`textGlow`, the list of shadows, also acts as a look: it draws a glow behind display text such as titles and headings. It doesn't change fonts or title colors on its own.

None of these hide anything. The built-in themes are made from the same flags, so a theme can be Neon Pulse in another color.

## Nav surface

`navSurface` says how the top bar, the sidebar and the phone bottom bar are filled.

| Value | Fill |
|---|---|
| `solid` | The user's navbar color, or `surface` |
| `translucent` | The same color at about 70% opacity |
| `transparent` | No fill on top bars, back buttons and the Atlas bar. Sidebars, drawers and the phone bottom bar keep a backing so they stay readable |
| `glass` | A glass pane, which blurs where the device can |

Each app handles these a little differently. The [support table](Themes#what-each-app-draws) has the details.

## Card focus

`card` has two optional keys:

| Key | Values | Default | What it does |
|---|---|---|---|
| `focusScale` | a number from 1.0 to 1.15 | the app's own | How much a focused card grows. It only applies while the user has card focus expansion on. With it off, cards don't grow at all. Modern and Carousel Home rows widen the focused card instead, so you'll see this in Classic rows and library grids |
| `focusEffect` | `ring` or `glow` | `ring` | `ring` draws only the focus border. `glow` also draws `borders.focusGlow` around the focused card |

## Layout picks

`layout` suggests styles the apps already have, such as where the nav bar sits or which details style to use. It never adds or hides anything.

```json
"layout": {
  "global":  { "detailScreenStyle": "premiere", "homeRowsStyle": "carousel" },
  "tv":      { "navbarPosition": "left", "sidebarStyle": "reel" },
  "mobile":  { "navbarPosition": "bottom", "bottomNavbarStyle": "dock" },
  "desktop": { "navbarPosition": "top", "topNavbarStyle": "atlas" }
}
```

- **Scopes:** `global`, `tv`, `mobile` and `desktop`, all optional. A device takes `global` first, then the picks for its own kind of device on top. Phones and tablets count as `mobile` in Moonfin. The editor calls `mobile` Phone.
- **Keys** are the same names the apps sync settings under. An app skips a key or value it doesn't have and still takes the rest.
- **When it applies:** only when someone picks the theme in an app and says yes to its layout. See [Themes with their own layout](Themes#themes-with-their-own-layout).

| Key | Editor name | Values |
|---|---|---|
| `navbarPosition` | Navigation | `top`, `left`, `bottom` |
| `topNavbarStyle` | Top bar | `classic`, `tabline`, `atlas` |
| `sidebarStyle` | Sidebar | `classic`, `reel`, `mosaic` |
| `bottomNavbarStyle` | Bottom bar | `dock`, `split`, `strip` |
| `detailScreenStyle` | Details style | `classic`, `modern`, `spotlight`, `nouveau`, `minimalist`, `stage`, `premiere`, `quickLook`, `frost`, `marquee` |
| `homeRowsStyle` | Home rows | `v1` (Classic), `v2` (Modern), `carousel` |
| `libraryStyle` | Library style | `classic`, `modern`, `docked` |
| `musicLibraryStyle` | Music library | `classic`, `quickAccess`, `immersive` |
| `bookLibraryStyle` | Book library | `classic`, `readingRoom`, `bookstore` |
| `calendarStyle` | Calendar | `agenda`, `countdown` |
| `mediaBarMode` | Media bar | `moonfin`, `makd`, `bookshelf`, `gallery`, `banner`, `aya`, `off` |
| `mediaBarRowPeek` | Peek home rows | `true`, `false` |
| `homeBackdropStyle` | Home backdrop | `off`, `fullScreen`, `corner`, `top` |
| `detailsBackdropEnabled` | Details backdrop | `true`, `false` |
| `detailsScreenBlur` | Details blur | a whole number from 0 to 25, as a number or as text |
| `browsingBlur` | Browsing blur | a whole number from 0 to 25, as a number or as text |
| `detailExpandedTabs` | Expanded tabs | `true`, `false` |
| `posterSize` | Poster size | `small`, `medium`, `large`, `extraLarge` |

`homeRowsStyle` sets the type for every row the user left on All. A row the user gave its own type keeps it.

## Screen layouts

`screens` lays out a whole screen as a tree. The tree is made of boxes that hold other boxes or blocks, and the blocks are the parts the app draws itself, such as the title or the cast. A theme decides where things go. The app still draws them, loads them and decides where focus starts.

Three screens take a tree:

| Screen | What it lays out | The top box has to be |
|---|---|---|
| `details` | A movie, show, season, episode, collection, music video or other video, from the library or from Seerr | a `column` |
| `person` | A person's page, from the library or from Seerr | a `column` |
| `mediaBar` | One slide of Home's media bar | an `overlay` |

```json
"screens": {
  "details": {
    "global": { "type": "column", "children": [{ "block": "poster", "align": "center" }, "title", "info", "actions", "overview"] },
    "tv": {
      "type": "column", "gap": "large",
      "children": [
        { "type": "row", "gap": "large", "children": [
          { "type": "column", "flex": 1, "children": ["poster", "actions"] },
          { "type": "column", "flex": 3, "gap": "small", "children": ["title", "info", "overview", "tracks", "facts", "episodes"] }
        ] },
        { "type": "rail", "itemWidth": 0.5, "children": ["cast", "similar"] }
      ]
    }
  }
}
```

- **Scopes:** under each screen, `global`, `tv`, `mobile` and `desktop` each hold one tree. A device uses the tree for its own kind of device, or `global` when there isn't one. Unlike layout picks, trees don't merge.
- **A block** is its id as text, like `"title"`, or `{ "block": "title" }` when it takes options.
- **A box** is `{ "type": "column", "children": [...] }` with one of the five box types below.
- **Without a tree** the screen uses the user's own style, as always.

### Boxes

| Type | Editor name | Lays out what it holds | Arrow keys move | Options of its own |
|---|---|---|---|---|
| `column` | Stack | top to bottom, full width | Up and Down | none |
| `row` | Side by side | side by side, sharing the width by `flex` | Left and Right | none |
| `grid` | Grid | in lines of `columns` cells | all four ways | `columns`, 2 to 6, default 2 |
| `rail` | Scrolling row | side by side in a line that scrolls | Left and Right | `itemWidth`, 0.15 to 1, each item's share of the rail's width, default 0.4 |
| `overlay` | Layers | in layers on top of each other | none | `height`, 0.2 to 1, its smallest height as a share of the screen's. Optional |

Options that work on any box or block:

- **`flex`**, a whole number from 1 to 12, is its share of a row's width. The default is 1.
- **`align`** places it in the space its box gives it: `topStart`, `top`, `topEnd`, `start`, `center`, `end`, `bottomStart`, `bottom` or `bottomEnd`. Inside an overlay both directions count. Everywhere else only the left to right part does.

Options that work on any box:

- **`gap`** is the space between what it holds: `none`, `small`, `medium` (the default) or `large`. An overlay also keeps its layers that far from its edges.
- **`surface`** is `none` (the default) or `card`, which draws the theme's card behind the box. In the media bar that card takes the user's Media Bar Overlay Color and Opacity instead.

`start` and `end` mean left and right in left to right languages.

### How focus moves

Boxes never take focus. Focus moves between blocks, following the tree:

- An arrow key moves to the nearest block that way inside the same box.
- At the edge of a box, focus climbs out to the nearest box that has something that way. At the top of the tree it goes to the app's nav bar when that's the way the nav lies, and otherwise stays put.
- Coming back into a box lands on the block that had focus last.
- A block with nothing to focus right now, like an empty cast, is skipped.
- The app picks where focus starts, such as Play on details.

### Details blocks

| Block | Editor name | What it is | Takes focus |
|---|---|---|---|
| `backdrop` | Backdrop | The backdrop. In an overlay it fills the overlay, anywhere else it's a 16:9 picture. Left out, it's drawn behind the whole page | No |
| `poster` | Poster | The poster, or an episode's still | No |
| `title` | Title | The logo, or the name when there's no logo | No |
| `info` | Details line | Year, runtime and the like, the ratings and the tagline | No |
| `overview` | Overview | The overview. On a TV it opens up when it's long | When it's long |
| `actions` | Buttons | Play and the other buttons, and Seerr's request buttons. **Required** | Yes |
| `tracks` | Audio and subtitles | The audio, subtitle and version pickers | Yes |
| `facts` | People and studios | The people and studios behind the title | Yes |
| `episodes` | Episodes | A show's seasons and episodes, or the other episodes of an episode | Yes |
| `collection` | Collection titles | A collection's own titles | Yes |
| `cast` | Cast | The cast | Yes |
| `extras` | Extras | Trailers, featurettes and other extras | Yes |
| `chapters` | Chapters | The chapters, where the title has them | Yes |
| `collections` | In collections | The collections the title belongs to | Yes |
| `similar` | More like this | Similar titles | Yes |
| `reviews` | Reviews | Reviews, where the app shows them | Yes |
| `seerrFacts` | Seerr facts | Seerr's status, release dates, budget, revenue and languages | Yes |
| `seerrTags` | Seerr tags | Seerr's genre and keyword chips | Yes |
| `streaming` | Streaming on | Where the title streams | Yes |
| `seerrCollection` | Seerr collection | The collection Seerr says the title belongs to | Yes |
| `seerrRows` | Seerr picks | Seerr's recommendations and similar titles | Yes |

A theme can't hide content. Every block the tree leaves out, apart from `backdrop` and `poster`, is added at the end of the page. The user's own section switches still hide sections the way they always have.

Albums, artists, playlists and anything else that isn't listed above open in the user's own details style.

### Person blocks

| Block | Editor name | What it is | Takes focus |
|---|---|---|---|
| `backdrop` | Backdrop | The person's own backdrop, or one from their titles when they have none | No |
| `poster` | Photo | Their photo | No |
| `title` | Name | Their name | No |
| `info` | Born and died | Birth and death dates, age and birthplace | No |
| `overview` | Biography | The biography. On a TV it opens up when it's long | When it's long |
| `actions` | Favorite | Favorite, Display and their links. Someone who's only in Seerr gets the row without Favorite | Yes |
| `filmography` | Movies and shows | Their titles in the library, a row for each kind | Yes |
| `appearances` | Acting, from Seerr | What Seerr lists them acting in | Yes |
| `crew` | Behind the camera | What Seerr lists them working on behind the camera | Yes |

No block is required here. As on details, the blocks a tree leaves out, apart from `backdrop` and `poster`, are added at the end.

### Backdrop options

The `backdrop` block on details and person pages takes two options:

- **`scrim`** is how the art is darkened: `flat` (the default, even all over), `bottom` (darkest at the bottom), `start` (darkest on the start side) or `none`. It's drawn in `colors.scrim`, as strong as the user's Details Background Blur makes it.
- **`position`** is which part of the art stays in view when it's cropped to fit. It takes the `align` values, and the default is `center`.

### Media bar blocks

The media bar is a fixed box that doesn't scroll, so its tree starts with an `overlay`. That overlay's `height` is the bar's height as a share of the screen. Without it, the bar is as tall as the Moonfin style makes it.

```json
"screens": {
  "mediaBar": {
    "tv": {
      "type": "overlay", "height": 0.8, "gap": "large",
      "children": [
        { "block": "backdrop", "scrim": "start" },
        { "type": "column", "align": "start", "gap": "small", "children": ["logo", "info", "overview", "buttons"] },
        { "block": "dots", "style": "bars", "align": "bottomStart" },
        { "block": "arrows", "style": "pair", "align": "bottomEnd" }
      ]
    }
  }
}
```

| Block | Editor name | What it is | Options |
|---|---|---|---|
| `backdrop` | Backdrop | The slide's art and its trailer. Right under the top overlay it covers the whole bar, and a trailer only plays then | `scrim` (default `none`), `image`, `position` |
| `logo` | Title logo | The logo, or the title when there's none. **Required** | |
| `release` | New release label | A label such as New Season | |
| `info` | Details line | Year, age rating, runtime and genres | |
| `ratings` | Ratings | The ratings the user's media bar settings pick | |
| `overview` | Plot | The plot, 2 lines on phones and 3 elsewhere | |
| `buttons` | Buttons | Info, Play and Favorite. Titles from outside the library only get Info | |
| `dots` | Slide dots | One mark per slide | `style`: `dots` (default) or `bars` |
| `arrows` | Arrows | Previous and next, for a mouse | `style`: `edges` (default, one at each side) or `pair` (side by side where you put them) |

- **`image`** on the backdrop picks the art: `backdrop` (the default), `thumb` for the landscape thumbnail, or `banner` for the wide banner art, which suits a short bar. A title without that art uses its backdrop.
- **`scrim`** on the backdrop takes the same values as on details, drawn in the user's Media Bar Overlay Color at their Media Bar Overlay Opacity.
- **Left out:** only `logo` is required, and nothing the tree leaves out comes back except `arrows`. Left out, the arrows sit at the bar's edges on TVs and computers. Phones and tablets swipe instead and never show them.
- **On a TV** the whole bar is one focus stop. Without `buttons`, Left and Right turn the slides, OK opens the title and a long press plays it. With `buttons`, Left and Right move across them first.
- **While a trailer plays**, everything but the backdrop and the arrows fades out.
- **Fit:** the bar doesn't grow to fit its tree. A column that's too tall shrinks to fit, and anything else past the bottom is cut off. A short bar, or one with Peek Home Rows on, has room for fewer blocks.
- **Style:** while the user has the theme's layout on, the tree draws in place of whatever Media Bar Style they picked, unless they picked Off.

### Media bar looks

`look` on the media bar's top overlay draws the tree the way one of Moonfin's own bars draws: `moonfin`, `makd`, `aya` or `banner`. This lets a theme start from a built-in bar and move its parts around.

```json
"screens": {
  "mediaBar": {
    "global": {
      "type": "overlay", "look": "makd",
      "children": [
        "backdrop",
        { "type": "column", "align": "bottomStart", "children": ["logo", "release", "info", "overview", "buttons"] },
        { "block": "dots", "align": "bottomEnd" },
        "arrows"
      ]
    }
  }
}
```

- **Parts and spacing:** each block draws with that bar's own parts, and the space between them is that bar's, so `gap` doesn't apply inside a look bar. A block the bar doesn't have, like `buttons` under `aya`, draws the way it does without a look.
- **Places:** each layer of the top overlay lands where that bar puts that part. Under `moonfin`, a column at `topStart` sits where Moonfin's logo goes, a `card` column at `bottom` becomes Moonfin's info box and `dots` at `bottom` are its pill.
- **The art** draws the way the bar draws it: Moonfin's fade at the bottom, MakD's slow zoom and wash, Aya's art inside its frame, and Banner's banner over a blurred copy.
- **Slide marks:** a look keeps its own marks. MakD and Banner draw dots and Aya draws bars. Set the dots block's `style` to the other kind, `bars` under `makd` or `banner`, or `dots` under `aya`, and the bar draws the tree's own bars or dots instead.
- **Frames:** `aya` and `banner` draw their frame and focus ring around the whole bar. Aya's frame grows a little on focus when card focus expansion is on.
- **Banner** leaves the logo out while a slide shows its banner, since the banner carries the title.
- **MakD** puts the genres on a line of their own under `info`, and leads that line with the scores unless the tree places `ratings` itself.
- **Home** treats a look bar like the bar it copies: its height, whether the first row peeks into it, and whether trailers play. `height` on the top overlay still sets the height.

The editor's Start from list writes each of the four bars as a tree with its look, so you can start there and change what you like.

### Using a layout on a device

Like layout picks, a theme's trees only apply after someone picks the theme and says yes. The answer stays on that device and never syncs. The Details and Media Bar settings each have their own **Use the Theme's Layout** switch, shown while the theme has a tree for it. The Details one covers the person page too. **Restore my previous layout** puts both switches back how they were. Kids Mode always keeps its own screens.

## What gets refused

Servers, the Theme Store check and the editor's export all refuse a theme with any of these errors:

- A missing required field, or the wrong type, such as text in `isGlass` instead of true or false.
- A color that isn't `#RRGGBB` or `#AARRGGBB`.
- A number out of its range, such as a `focusScale` of 1.2 or a `blurRadius` of 80.
- A `navSurface`, `focusEffect` or layout value that isn't in its list. Layout keys and scopes the format doesn't know are allowed, so a newer app can add them.
- A `schemaVersion` other than 1 or 2.
- An id that breaks the pattern, uses capitals, or is one of the built-in ids.
- A script tag in `displayName`, `description` or `author`, or an `author` over 80 characters.
- A file over 256 KiB, or one that isn't valid JSON.
- A screen tree that breaks a tree rule (below).

A screen tree is refused, and an app ignores it and keeps its normal style, when:

- the top box isn't the one the screen starts with
- a block isn't one the screen has, or it's placed twice
- a required block is missing: `actions` on details or `logo` in the media bar
- a box has no children or more than 24, or a node has both `block` and `type`
- the tree is more than 6 levels deep or has more than 64 nodes
- a rail sits inside another rail
- an overlay holds more than one part that takes focus
- an option has the wrong type, is out of range, or belongs to a different box or block
- `look` is anywhere but the media bar's top overlay, or isn't one of the four looks

Screens and scopes the format doesn't know are allowed. A block id that an app doesn't know makes that app ignore the whole tree, so a new block needs a newer app.

### Warnings

Some themes are valid but hard to read. These get a warning instead of an error:

- **Contrast:** 4.5:1 for `onBackground` on `background` and for `onSurface` on `surface`. 3:1 for `onAccent` on `accent`, `onButtonNormal` on `buttonNormal`, `onButtonFocused` on `buttonFocused`, and the focus border color on `background`. See-through colors are checked as they look over the background.
- **Light background:** a `background` with a relative luminance above 0.5. Light themes aren't supported yet, and parts of the apps would draw white text on one.
- **Fonts:** a font name that isn't one of the five above.

A server still takes a theme with warnings and lists them in the upload result. The Theme Store doesn't: a new or changed theme there has to pass with no warnings. See [Warnings](Themes#warnings).

## Installing and sharing a theme

- **On your own server:** upload the file under the Themes tab of the Moonbase page. See [Uploading a custom theme](Themes#uploading-a-custom-theme).
- **For everyone:** add it to the Theme Store with a pull request. See [Sharing a theme in the Theme Store](Themes#sharing-a-theme-in-the-theme-store).
- **Back into the editor:** **Import** opens any theme file, and fields the editor doesn't know stay as they are when you export again.

Version 2 themes need Moonbase 3.2 on the server and Moonfin 3.2 apps to draw everything. 3.1 apps get a version 1 copy that keeps the colors and skips the rest.

# Home Rows

Besides rows from your own library, the Moonfin apps can fill Home with rows from outside it: charts from IMDb, TMDB, MDBList and JustWatch, what's popular on each streaming service, Seerr's discover rows, upcoming releases from Sonarr and Radarr, a seasonal holiday row, and lists you pick yourself. Moonbase fetches all of them on the server, and the API keys stay there too. This page lists every one and what it needs.

A title you already have opens your copy. Anything else opens a page of its own, where you can request it when Seerr is set up.

## Adding a row

The apps only offer a row when your server can fill it, so a row missing from the list usually means a key or a setting on the server, see [What each row needs](#what-each-row-needs).

In every app, rows are added under Settings > Appearance > Home Screen > **Rows**. In Moonfin for phones, computers, Android TV and Apple TV, outside rows are grouped by where they come from: IMDb, TMDB, streaming services, MDBList and JustWatch.

Your row layout syncs to your other devices through [Settings Sync](Settings-Sync), and an admin can set the starting layout for everyone in the home layout builder, see the [Admin Guide](Admin-Guide).

In Moonfin and the Smart TV app, the **External Sources** part of the Home Screen settings sorts the IMDb, TMDB and Seerr rows, picks the holidays for the seasonal row, chooses what the Upcoming rows show, and holds your custom rows.

## What each row needs

"A TMDB key" or "an MDBList key" means either the server-wide key an admin pastes on the Integrations tab, or the user's own key. Both keys are free, see the [Admin Guide](Admin-Guide).

| Rows | What they need |
|------|----------------|
| IMDb charts | An MDBList key |
| TMDB charts | A TMDB key |
| TMDB picks and streaming services | A TMDB key and Moonbase 3.1.1 |
| MDBList charts and Watching on MDBList | An MDBList key |
| JustWatch | An MDBList key and Moonbase 3.1.1 |
| Seerr rows | Seerr set up in Moonbase, see [Seerr Setup](Seerr-Setup) |
| Upcoming Movies and Upcoming Series | Moonbase 3.1.0 with Sonarr and Radarr reachable, see [Calendar](Calendar) |
| Seasonal row | Moonbase. On Emby also a server-wide TMDB key |
| Custom rows | A TMDB key for TMDB and Letterboxd lists, an MDBList key for MDBList lists |

## The rows

### IMDb

IMDb Top 250 Movies, IMDb Top 250 TV Shows, IMDb Most Popular Movies, IMDb Most Popular TV Shows and IMDb Lowest Rated Movies.

These are IMDb's own charts, but Moonbase reads them from MDBList, because IMDb blocks other sites from reading its charts. MDBList has a list that mirrors each one:

| Row | MDBList list |
|-----|--------------|
| IMDb Top 250 Movies | [snoak/imdb-top-250-movies](https://mdblist.com/lists/snoak/imdb-top-250-movies) |
| IMDb Top 250 TV Shows | [snoak/imdb-top-250-shows](https://mdblist.com/lists/snoak/imdb-top-250-shows) |
| IMDb Most Popular Movies | MDBList's official [moviemeter](https://mdblist.com/lists/official/movies/moviemeter) list, movies only |
| IMDb Most Popular TV Shows | MDBList's official [moviemeter](https://mdblist.com/lists/official/shows/moviemeter) list, shows only |
| IMDb Lowest Rated Movies | [carpenter_/imdb-charts-bottom-100-films](https://mdblist.com/lists/carpenter_/imdb-charts-bottom-100-films) |

The two Most Popular rows come from MDBList's own list. The others are lists kept by MDBList users, so one of those rows can fall behind IMDb if its owner stops updating it.

IMDb Top Rated English Movies is gone, since no list on MDBList mirrors it.

Like the other outside rows, Moonbase fetches a chart the first time someone asks for it and keeps it for a day.

### TMDB

- **Charts:** Popular Movies, Top Rated Movies, Now Playing Movies, Upcoming Movies, Popular TV, Top Rated TV, Airing Today TV, On The Air TV, Trending Movies (Daily), Trending Movies (Weekly), Trending TV (Daily), Trending TV (Weekly), Trending All (Daily) and Trending All (Weekly).
- **Picks:** Korean Dramas, Popular Anime, New Digital Releases and Hidden Gems. These need Moonbase 3.1.1.
- **Streaming services:** Popular on Netflix, Prime Video, Disney+, HBO Max, Apple TV and Paramount+, with movies and shows mixed together by popularity. These need Moonbase 3.1.1.

The streaming service rows and New Digital Releases follow the country your device is set to.

### MDBList

- **Watching on MDBList:** what MDBList's users are watching right now.
- **Charts:** Most Watched Movies This Week, Most Watched Shows This Week, Most Watched Movies This Year, Most Watched Shows This Year, Most Anticipated Movies, Most Anticipated Shows, Streaming Chart Movies and Streaming Chart Shows. They come from MDBList's own official lists.

### JustWatch

Top Streaming Movies Today and Top Streaming Shows Today, JustWatch's daily streaming chart read through MDBList. They follow your device's country for the US, the UK, Canada, Australia and Germany, and show the US chart everywhere else. They need Moonbase 3.1.1.

### Seerr

Trending, Popular Movies, Popular Series, Upcoming Movies, Upcoming Series, Recently Added, your Recent Requests and Watchlist, rows for movie genres, series genres, studios and networks, a shortcuts row, and any sliders your Seerr admin added to Seerr's own Discover page.

### Upcoming

Upcoming Movies from Radarr and Upcoming Series from Sonarr, the same data as the apps' Calendar. They skip what's already on the server unless you turn that off under **Upcoming Calendars**, and they can end with a card that opens the Calendar. They need everything the [Calendar](Calendar) needs.

### Seasonal

A row of holiday movies you own, plus Seerr suggestions when Seerr is set up, around New Year's, Valentine's Day, Easter, Pride, Halloween, Thanksgiving, Christmas, Lunar New Year and Diwali. **Seasonal Row** in the Home Screen settings unticks holidays, picks the country, and can keep a row up all year.

On Emby, paste a **Server-wide TMDB API Key** and run **Moonfin Seasonal Keywords Sync** under Scheduled Tasks. Emby doesn't keep TMDB keywords, so until that task has run no movie can match a holiday.

## Custom rows

A custom row turns a list from somewhere else into a Home row:

- **TMDB:** a list, by its ID or address, or a collection.
- **MDBList:** a list, by its address or by the owner's username and the list's name.
- **Letterboxd:** a user's list, watchlist, diary or films.

In Moonfin for phones, computers, Android TV and Apple TV, add one under Settings > Appearance > Home Screen > **Custom Rows** > **Add a New Custom Home Row**. The Smart TV app has the same **Custom Rows** screen. The Roku app shows the custom rows you set up in another app, since they sync, but has no form of its own. An admin can add custom rows to everyone's Home from the **Custom Lists** tab of the home layout builder.

Each row can be sorted by when titles were added to the list, name, popularity, release date or rating, or shuffled. Moonbase keeps each row for 24 hours, and **Refresh Custom Rows** in the Home Screen settings fetches them again right away. On Jellyfin the **Moonfin Custom Lists Sync** task refreshes every custom row on a schedule.

## Parental limits

Chart and custom rows follow each user's parental limit, using the age rating TMDB has for each title. Under a limit, a title with no known rating is left out. Without any TMDB key nothing can be checked, so a user with a limit gets empty IMDb, MDBList and Letterboxd rows. Set a **Server-wide TMDB API Key** to fix that.

## Plex and Silo

- **Moonbase for Plex** serves every row on this page. On Plex the Upcoming rows read Sonarr and Radarr straight from its own Calendar settings, see [Calendar](Calendar). The Roku app doesn't show Seerr rows on Plex yet.
- **Silo** has none of these rows. Silo's own Home sections can be added in the Rows list instead, and the seasonal row shows Silo's own Seasonal Picks.

## When a row doesn't show

See [IMDb, MDBList or custom rows don't show on the home screen](Common-Problems#imdb-mdblist-or-custom-rows-dont-show-on-the-home-screen) in Common Problems.

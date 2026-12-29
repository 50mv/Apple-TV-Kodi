# Orchard Animes

**A Kodi 21 and 22 skin inspired by the Apple TV app, with an anime section kept apart from TV shows.**

![Home](screenshots/home.png)

> [!WARNING]
> **Provided "as is", without warranty of any kind and without support.**
> This is a personal project, shared in case it is useful to someone. I do not answer help or feature requests, I promise no fixes or updates, and you use it at your own risk. You are free to copy and modify it under its licences.

## What it adds to Orchard

- **A separate anime section**: featured banner, resume row, genres and full list. Anime no longer show up under TV shows. [It needs a scraper that handles anime](#the-anime-section).
- **Apple TV style show pages**: season tabs, with the episodes right below and ready to play, then the cast.
- **Genres that lead straight to the show page**: picking a TV show or an anime in a genre opens its main page, not yet another season list.
- **A main button that plays the right episode**: the one in progress, else the first unwatched.
- **Resume rows** with progress for movies, TV shows and anime on the home page.
- **A sidebar** with the Kodi profile and the time.
- **An info panel in the player**: poster, genre, rating and description, over the video.
- **Episode chaining** within a season (optional, off by default).

| Sidebar | Anime |
|---|---|
| ![Sidebar](screenshots/sidebar.png) | ![Anime](screenshots/anime.png) |
| **Show page** | **Episodes** |
| ![Show page](screenshots/show.png) | ![Episodes](screenshots/episodes.png) |

*Titles and artwork in the screenshots are made up. They were taken with Kodi in French; the skin follows Kodi's language, except for the "Animés" section name and a few row titles, which are always in French.*

## Install

1. Download the `skin.orchard.animes-….zip` file from the [latest release](https://github.com/50mv/Apple-TV-Kodi/releases/latest) (not the "Source code" files). Do not unzip it.
2. In Kodi, go to **Settings → System → Add-ons** and turn on **Unknown sources**.
3. Go to **Settings → Add-ons → Install from zip file** and pick the file.
4. Accept the skin change.

There are no automatic updates: to change version, install the new zip the same way.

## The anime section

> [!IMPORTANT]
> **This section needs a scraper add-on that handles anime, and the skin does not include one.** It only shows what Kodi has scraped into its library. If you have no such scraper, turn the section off (see below).

**To use it**

1. Install a scraper add-on that handles anime.
2. Put your anime in a folder whose name starts with `Anime` or `Animé` (for example `/Media/Anime/My show/`): the skin recognises them by that folder name.
3. Add that folder to Kodi as a TV show source, choose the scraper, and let Kodi scan it.

**To turn it off**

Go to **Settings → Skin settings → Main menu items**, and turn off **Animés**. This removes it from the sidebar. Shows stored in an `Anime…` folder still stay out of the TV Shows page: rename the folder if you want them there.

## Tested on

- **Kodi 22** (pre-release) on Linux: in everyday use.
- **Kodi 21.3** on Linux: each version is tested on it.

Not tested on Windows or Android.

## Credits and licences

- **[Orchard](https://github.com/aznmm/Apple-TV-Kodi)** by aznmm: the skin this one is based on. Its original README is kept in [README-Orchard.md](README-Orchard.md); the add-on repository it describes is on aznmm's side, not here.
- **Estuary** by phil65 and Ichabod Fletchman (Team Kodi): the skin Orchard is built on.
- **Inter** typeface: SIL Open Font License 1.1.

Code: GPL 2.0. Artwork: CC BY-SA 4.0. See [LICENSE.txt](skin.orchard.animes/LICENSE.txt). The modifications were made with the help of an AI assistant (Claude).

Unofficial project, not affiliated with Apple or Team Kodi. Apple TV is a trademark of Apple Inc.

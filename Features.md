Everything NSWHunter does, by subject. Each title links to the page that goes deeper.

## Finding what is missing

- Reads your library from [switch-library-manager-web](https://github.com/DeLFuS77/switch-library-manager-web): every
  game, the update you have, the latest update, and the DLC you have and miss.
- Searches through **Prowlarr**, or on **Newznab** (usenet) and **Torznab** (torrent) indexers directly, several at once.
- Looks at the newest posts of your indexers every round, and searches every game that misses something by name on a
  schedule you choose. See [Searching and API limits](Searching-and-API-limits).
- Optionally searches missing [DLC](DLC) too, per DLC and as DLC packs.
- Looks for games that are not in your library yet, from a wishlist of your own: **Add Game** finds them by name in the list of
  all Switch games, with their picture and release date, or takes a pasted list. See [Wishlist](Wishlist).
- Only the first Nintendo Switch: releases for the Switch 2, for other consoles and for the PC (also repacks) are ruled out.

## [Judging releases](How-a-release-is-judged)

- Recognises the game by its title ID or its whole name, and tells a sequel from the game itself.
- Works out which update a release is, also when its name only has a visible version like `v1.7.1`, with a version
  ladder per game.
- Gives every release a **score from 1 to 10**, the chance that it is the right download, and says why.
- Rules out the base game, versions you already have, other platforms and DLC that is not yours, and shows what was
  ruled out so you can overrule it.
- Keeps the same release from several indexers once, from the indexer with the highest priority.

## Sending and following

- Sends to **NZBGet**, **SABnzbd**, **qBittorrent**, **Transmission** or **uTorrent**, or lets Prowlarr hand a
  release to its own download client.
- [Automatic download](Automatic-download) from a score you choose, or everything by hand.
- Follows every download: progress in the Queue, and the next release when one fails. See [After sending](After-sending).
- Keeps failed downloads out of the lists, and does not offer the same usenet release again from another indexer.
- Optionally [puts a finished download in the folder of its game](Importing), as Sonarr and Radarr do, and never
  overwrites a file or writes outside a root folder.
- Asks switch-library-manager-web to scan when a download is done, so the update shows up sooner.
- Removes a download from the queue, and if you want from the download client and onto the blocklist.

## The panel

- Laid out like Sonarr and Radarr: a bar on top, the menu on the left, a toolbar per page. See the
  [Tour of the panel](Tour-of-the-panel).
- **Games** as a table or as posters, with a page per game.
- **Wanted** with bulk actions: search, download or ignore the games you tick.
- **Interactive Search** per game, with a search term of your own and **Download All** for everything it misses.
- Every list sorts by a click on the head of a column.
- A **File Browser** to choose a folder of the container by clicking, instead of typing its path.
- **Queue**, **History** and **Blocklist**, with a details window per row.
- **System**: health, tasks, backups, what changed per version, events and log files.
- Light and dark, your own date and time format, and it works on a phone.

## [Notifications](Notifications-and-Telegram)

- **Telegram**, **Discord** and **Apprise**, each with its own choice of what it is told.
- Optionally **choose in Telegram**: a message per release with buttons to download or reject it.

## [Security](Security)

- A login screen of its own, with a made-up password at the first start that has to be changed.
- Optional **two-step login** with an authenticator app.
- Optional **HTTPS**, with your own certificate or one NSWHunter makes itself.
- A list of the browsers that are logged in, to log out one or all others.
- A container that never is root, cannot write its own file system and has no capabilities.
- Keys and passwords never go back to the browser, and are never sent to another address than the one they were
  saved for.

## Keeping it running

- [Backups](Backups) of the settings and the state, every week, optionally encrypted, restored without a restart.
- A log file per day, in three levels of detail.
- A health check for Docker, and a `/health` address for a monitor of your own.

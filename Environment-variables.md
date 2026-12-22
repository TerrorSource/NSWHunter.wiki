Almost everything is set in the panel and kept in `settings.json` in the config folder. An environment variable only gives the
**first** value: once a setting was saved in the panel, the saved value counts. A few things can only be set here.

- [The container](#the-container)
- [Only here: timing and details](#only-here-timing-and-details)
- [First values of settings](#first-values-of-settings)
- [Read once: the first indexer, download client and connection](#read-once-the-first-indexer-download-client-and-connection)

The repository has an [example file](https://github.com/TerrorSource/NSWHunter/blob/main/.env.example) with all of them.

## The container

| Variable | Default | What |
|---|---|---|
| `TZ` | `Etc/UTC` | Your time zone, like `Europe/Amsterdam`. The log and the panel use it |
| `PORT` | `3033` | The HTTP port of the panel in the container |
| `PUID`, `PGID` | `1000` | Only when the container starts as root (without `user:`): the user it runs as and that owns the config folder. See [Installation](Installation#starting-as-root-instead) |

## Only here: timing and details

| Variable | Default | What |
|---|---|---|
| `SYNC_INTERVAL_MINUTES` | `60` | How often a round runs (at least 5) |
| `WATCH_SECONDS` | `120` | How often the download clients are asked how the downloads are doing |
| `BACKLOG_PER_RUN` | `0` | At most this many games are searched by name per round; 0 is no limit |
| `SEARCH_DELAY_SECONDS` | `3` | The pause between two searches by name |
| `SEARCH_BY_TITLE_ID` | `false` | Search every game by title ID too, also when its name finds releases. Doubles the number of API calls |
| `AUTO_BUNDLES` | `false` | Also send bundles (base game with update) by themselves |
| `MAX_GRABS_PER_RUN` | `10` | At most this many releases are sent by themselves per round |
| `PROWLARR_INDEXER_IDS` | empty | Use only these indexers of Prowlarr (their IDs, separated by commas). Empty is all of them |
| `TITLEDB_VERSIONS_URL` | two addresses | Where the list of every update with its date comes from. Several addresses, separated by commas: the first one that answers. Empty: do not use it |
| `TITLEDB_TITLES_URL` | the list of switch-library-manager-web | Where the names, pictures and release dates of all games come from, for Add Game: `titles.json`, compressed with zstd or not. Fetched once a week. Empty: Add Game searches your indexers by name |

See [Searching and API limits](Searching-and-API-limits) and [Automatic download](Automatic-download).

## First values of settings

| Variable | Default | In the panel |
|---|---|---|
| `SLM_URL`, `SLM_API_KEY` | empty | Settings > Connect: the library |
| `SLM_WISHLIST` | `true` | Settings > Connect: Use Wishlist from Switch-library-manager-web |
| `AUTO_DOWNLOAD` | `off` | Media Management: `off`, or `5` to `10` |
| `AUTO_WISHLIST` | `false` | Media Management: Automatic Download for the Wishlist |
| `MIN_GAME_MB` | `20` | Media Management: Minimum Size of a Game. A release of a whole game for the wishlist under this many MB is ruled out; `0` = no minimum |
| `INCLUDE_DLC` | `true` | Media Management: Missing DLC |
| `SEARCH_INTERVAL_HOURS` | `24` | Media Management: `6`, `12`, `24` or `48` |
| `GRAB_WAIT_MINUTES` | `30` | Media Management: `30`, `60`, `120`, `360` or `1440` |
| `HIDE_FAILED_DOWNLOADS` | `true` | Media Management: Hide Failed Downloads |
| `IMPORT_COMPLETED` | `true` | Media Management: Import Completed Downloads. The root folders are set in the panel only |
| `FOLDER_TEMPLATE` | `{TITLE_NAME} [{TITLE_ID}]` | Media Management: Folder Name Template |
| `DELETE_EMPTY_FOLDERS` | `true` | Media Management: Delete Empty Folders in Download Folder |
| `CLEANUP_EXTENSIONS` | `.nfo, .jpg, .jpeg, .png, .sfv, .txt, .url, .par2, sample` | Media Management: Cleanup File Extensions |
| `REMOVE_COMPLETED` | `true` | Only for a download client saved by a version before 3.22: its Remove Completed. Since then a setting of each client |
| `PANEL_USER` | `admin` | General: the username |
| `PANEL_PASSWORD` | empty | General: the password, at least 8 characters. Empty: the first start makes one up |
| `PANEL_HOSTS` | empty | General: extra host names, separated by commas. These always work, also when other names are saved in the panel |
| `API_KEY` | made up at the first start | General: API Key, with which Prowlarr puts its indexers in NSWHunter |
| `SSL_ENABLED` | `false` | General: Enable HTTPS |
| `SSL_PORT` | `3443` | General: HTTPS Port |
| `SSL_CERT_PATH`, `SSL_KEY_PATH` | empty | General: the certificate and its key |
| `LOG_LEVEL` | `info` | General: `info`, `debug` or `trace` |
| `LOG_KEEP_DAYS` | `14` | General: `7`, `14`, `30` or `90` |
| `BACKUP_FOLDER` | `/config/backups` | General: the folder of the backups |
| `BACKUP_PASSWORD` | empty | General: the password that encrypts the backups |
| `BACKUP_INTERVAL_DAYS` | `7` | General |
| `BACKUP_RETENTION_DAYS` | `28` | General |
| `UI_THEME` | `auto` | UI: `auto`, `dark` or `light` |
| `UI_DATE_FORMAT` | `browser` | UI: `browser`, `iso`, `dmy`, `mdy` or `long` |
| `UI_TIME_FORMAT` | `browser` | UI: `browser`, `24` or `12` |
| `UI_RELATIVE_DATES` | `true` | UI: "3 hours ago" instead of the date |
| `UI_LONG_DATE_FORMAT` | `browser` | UI: `browser`, `dmy` (Tuesday, 25 March, 2026) or `mdy` (Tuesday, March 25, 2026) |
| `UI_COLOR_IMPAIRED` | `false` | UI: blue and orange instead of green and red |

A password in an environment variable can be read by everyone who can see the settings of the container. The panel
is the better place for it.

## Read once: the first indexer, download client and connection

Indexers, download clients and connections are lists in the panel. At the very first start these variables become
their first entries; after that they are not read again.

| Variable | What |
|---|---|
| `PROWLARR_URL`, `PROWLARR_API_KEY`, `PROWLARR_CATEGORIES` | A Prowlarr as the first indexer |
| `DOWNLOAD_CLIENT` | `nzbget`, `sabnzbd` or `prowlarr` |
| `NZBGET_URL`, `NZBGET_USER`, `NZBGET_PASSWORD` | An NZBGet as the first download client |
| `SABNZBD_URL`, `SABNZBD_API_KEY` | A SABnzbd as the first download client |
| `DOWNLOAD_CATEGORY` | The category of that download client (default `games`) |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `TELEGRAM_ASK` | A Telegram connection |
| `NOTIFY_URLS` | An Apprise connection |

The settings are in the menu on the left, laid out as in Sonarr and Radarr. Every field has its explanation next to it. Three things have to be filled in before anything runs: the library, an indexer and a download client.

![The overview of the settings](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/settings.png)

## 1. The library (Settings > Connect)

Click the card **Switch-library-manager-web** and fill in:

| Field | What |
|---|---|
| **URL** | The address of Switch-library-manager-web, like `http://192.168.1.10:3000` |
| **API Key** | Make one in Switch-library-manager-web under **My account > API keys > Make a key** |

**Read only** is enough for the key. With the **Editor** role NSWHunter can also ask the library to scan right after a download, so an update shows up sooner (see [After sending](After-sending)).

**Test** tries the address and the key without saving anything.

## 2. An indexer (Settings > Indexers)

**+** adds one:

| Type | What to fill in |
|---|---|
| **Prowlarr** | The address and the API key (in Prowlarr under **Settings > General > API Key**). NSWHunter searches all indexers of that Prowlarr and uses their priorities |
| **Newznab** | A usenet indexer directly: its address and API key |
| **Torznab** | A torrent indexer directly: its address and API key |

![The window of an indexer, with Test and Save](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/indexer-edit.png)

**Categories** says where to search. `1000` is Console with all its subcategories, which is the default; several numbers are separated by commas.

The Switch has no category of its own on most indexers. Releases that an indexer filed under another console (PS4, Xbox, Wii and so on), or that have another platform in the name, are ruled out.

Torrents are only searched when a torrent client is switched on.

### Or the other way round: Prowlarr puts its indexers in NSWHunter

Prowlarr keeps the indexers of its apps in step with its own. It has no NSWHunter, but NSWHunter answers as Radarr
does, so it is added as one:

1. In NSWHunter, copy the **API Key** under **Settings > General > Security**.
2. In Prowlarr, **Settings > Apps > +**, choose **Radarr**.
3. **Prowlarr Server**: the address at which NSWHunter reaches Prowlarr. **Radarr Server**: the address of NSWHunter,
   like `http://nas:3033`. **API Key**: the key of step 1.
4. Show the advanced settings, and set **Sync Categories** to **Console** and its subcategories. Radarr's own movie
   categories bring nothing for the Switch.
5. **Test**, then **Save**.

Each indexer of Prowlarr then shows up under **Settings > Indexers** as a Newznab or Torznab indexer, with "(Prowlarr)"
after its name, and searches through Prowlarr. Prowlarr adds, changes and removes them from then on. Remove the
indexer of the type **Prowlarr** in NSWHunter, or every search goes out twice.

Prowlarr reaches NSWHunter by an IP address or a name inside your home network; any other name has to be under
**Host Names** (see [Security](Security#host-names)). A new **API Key** (empty the field and save) has to be put in
Prowlarr too.

## 3. A download client (Settings > Download Clients)

| Type | For | What to fill in |
|---|---|---|
| **NZBGet** | usenet | Address, username, password, category |
| **SABnzbd** | usenet | Address, API key, category |
| **qBittorrent** | torrents | Address, username, password, category |
| **Transmission** | torrents | Address, username, password, category |
| **uTorrent** | torrents | Address, username, password, category (label) |
| **The download client of Prowlarr** | usenet | Nothing: Prowlarr hands the release to the client set up in Prowlarr itself |

A usenet release goes to the first usenet client in the list that is switched on, a torrent to the first torrent client.

Give NSWHunter a category of its own (the default is `games`), so its downloads do not mix with others.

**SABnzbd** checks after unpacking whether every file has an extension it knows. With its option *Deobfuscate final
filenames* (on by default) it takes an unknown extension for an obfuscated one and renames the file, and `.nsp` is not
on its list. Add `nsp, nsz, xci, xcz` to **Config > Special > ext_rename_ignore** in SABnzbd: it then leaves Switch
files as they are.

With **the download client of Prowlarr** NSWHunter cannot follow a download or remove it: only the time counts (see [After sending](After-sending)). It only takes usenet releases that a Prowlarr found.

## Cards

Indexers, download clients and connections are cards.

- **+** opens a window to choose what to add. A click on a card changes it.
- The window has **Delete**, **Test**, **Cancel** and **Save**.
- A card says whether its service answers. **Test All** in the toolbar asks all of them.
- Keys and passwords never go back to the browser. An empty field means: keep what is there.
- A key or password is only sent to the address it was saved for. If you change an address, fill in its key again.

## The other pages

These have defaults that work.

| Page | What is there |
|---|---|
| **Media Management** | [Automatic download](Automatic-download), [importing](Importing) and its root folders, how long to wait for the library and whether failed downloads are hidden ([After sending](After-sending)), how often to search ([Searching and API limits](Searching-and-API-limits)) and whether missing [DLC](DLC) is searched |
| **Connect** | Besides the library: connections for [notifications](Notifications-and-Telegram) |
| **General** | [Security](Security) (login, HTTPS, host names, two-step login, sessions), logging, and [backups](Backups) |
| **UI** | The format of short and long dates and of times, whether "3 hours ago" or the date is shown, light or dark, and a color-impaired mode with blue and orange instead of green and red |

The pages with single settings have **Save Changes** in the toolbar; it lights up when something was changed. Leaving such a page with changes that were not saved asks first.

## Logging (Settings > General)

| Level | What is written |
|---|---|
| **Info** | What happens |
| **Debug** | Also every search and every talk with a service |
| **Trace** | Also every release that was judged, with the verdict |

Debug and trace go to the output of the container and to the log files, not to the Events page. There is one log file per day in the folder `logs` of the config folder, named like `nswhunter_2026-03-25.txt`; **Log Retention** says how many days of them are kept (7, 14, 30 or 90).

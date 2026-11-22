The words the panel and this wiki use, in plain words.

## Games and versions

| Term | Meaning |
|---|---|
| **Title ID** | The number of a game on the Switch, 16 characters, like `0100ABCD0000A000`. The update of that game ends in `800`, its DLC have numbers of their own |
| **Base game** | The game itself, version 0. NSWHunter only looks for it for a game on the [wishlist](Wishlist) |
| **Wishlist** | The games that are not in your library yet, added with **Add Game** to be looked for. See [Wishlist](Wishlist) |
| **Update** | A newer version of a game. Nintendo numbers them internally in steps of 65536: `v65536` is update 1, `v131072` update 2 |
| **Internal version** | That number: `v131072`. Certain, because the library has the same numbers |
| **Visible version** | The version a player sees, like `1.7.1`. Says nothing by itself about which update it is |
| **Version ladder** | The link NSWHunter makes per game between visible versions and updates. See [How a release is judged](How-a-release-is-judged#the-version-ladder) |
| **DLC** | Downloadable content: an addition to a game with a title ID of its own |
| **DLC pack** | A release that holds DLC of a game without saying which |
| **DLC unlocker** | A small file that opens DLC of a game. A library may go on missing the DLC itself, so it scores low and is only sent with a click |
| **Bundle** | One release with the base game and an update, and sometimes DLC |

## Releases

| Term | Meaning |
|---|---|
| **Release** | One post on an indexer |
| **Candidate** | A release that may be the right one for something your library misses |
| **Score** | The chance from 1 to 10 that a candidate is the right download |
| **Ruled out** | A release of the game that does not take part, with the reason |
| **Rejected** | A release you turned down. It is on the Blocklist |
| **Blocklist** | Releases that are not offered or sent again: rejected ones and failed downloads |
| **Awaiting Choice** | There is a candidate that was never sent, and nothing is in the queue |
| **Not Recognised** | A download that was put in the folder of its game, while the library still misses what it was sent for. It left the Queue and counts as tried. See [Importing](Importing#when-the-library-still-misses-it) |
| **Rescan Folder** | The button on the page of a game that lets switch-library-manager-web scan its folders and then reads the game anew. Needs an API key with the Editor role |
| **Manual Import** | Pointing at a folder or a file yourself, to have its Switch files moved to the folder of a game. See [Importing](Importing#manual-import) |
| **Already Tried** | Every candidate was sent before, and it is still not in your library. It awaits a choice again when a release is found that was never sent. Interactive Search can send one once more, or forget that one was sent: the button next to the label "sent" |
| **Ignored** | An update or DLC you do not want. It is not searched or sent |

## Searching and sending

| Term | Meaning |
|---|---|
| **Indexer** | A site that lists what is on usenet or on torrent trackers |
| **Newznab**, **Torznab** | The two ways a program asks an indexer: for usenet and for torrents |
| **Prowlarr** | A program that holds your indexers and searches them all at once |
| **Category** | Where an indexer files a release. `1000` is Console with all its subcategories |
| **Download client** | The program that downloads: NZBGet, SABnzbd, qBittorrent, Transmission, uTorrent |
| **Grab** | Handing a release to a download client |
| **Round** | One turn of NSWHunter: read the library, look at the newest posts, search, send, follow. Every hour |
| **RSS Sync** | Looking at the newest posts of the indexers, without a search term |
| **Automatic Search** | Searching one game by name |
| **Interactive Search** | The window with everything that was found for one game, to choose from |
| **Library** | Your games as switch-library-manager-web knows them |

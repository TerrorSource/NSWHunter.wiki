A look at every page of the panel, in the order of the menu. The panel is laid out like Sonarr and Radarr: a bar on
top with a search box that finds a game from any page, the menu on the left, and a toolbar per page.

- [Games](#games)
- [Game page](#game-page)
- [Activity: Queue](#activity-queue)
- [Activity: History](#activity-history)
- [Activity: Blocklist](#activity-blocklist)
- [Wanted](#wanted)
- [Interactive Search](#interactive-search)
- [Settings](#settings)
- [System: Status](#system-status)
- [System: Tasks](#system-tasks)
- [System: Backup](#system-backup)
- [System: Updates](#system-updates)
- [System: Events and Log Files](#system-events-and-log-files)
- [On a phone](#on-a-phone)

The numbers in the menu are what waits: downloads in the queue, games awaiting your choice, and things that do not
work. The foot of the menu says what NSWHunter is doing and when the next round starts. The person on the top right
is your account, with **Log out**.

Every list sorts by the heads of its columns: a click on a head sorts on that column, a second click turns the order
around, and an arrow shows which. The choice is kept per list, in your browser.

## Games

![Games, as a table](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/games.png)

Every game of your library: the version you have, the latest, the DLC, the size, and whether it is complete. The
small picture comes from switch-library-manager-web.

| Toolbar | What it does |
|---|---|
| **Add Game** | Puts a game that is not in your library yet on the wishlist. See [Wishlist](Wishlist) |
| **Update All** | Starts a round now |
| **RSS Sync** | Looks at the newest posts of your indexers now |
| **Search All** | Searches every game that misses something by name now |
| **Options** | Which columns the table shows |
| **View** | Table or Posters |
| **Sort**, **Filter** | All, Missing something, Update missing, DLC missing, Complete |

![Games, as posters](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/games-posters.png)

In the **Posters** view the bar under a picture says whether the game misses something: red for an update, orange for
DLC, green for complete.

## Game page

![The page of one game](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/game.png)

The name of a game, anywhere in the panel, opens its page: its picture, the update you have and the latest, its DLC
and its size. **Missing** lists the update and every DLC it misses, with the status and the best release of each.
**History** lists what was sent, arrived and failed for this game. The toolbar has **Search Game**,
**Interactive Search**, **Rescan Folder**, **Manual Import** and **Ignore**; for a game of the
[wishlist](Wishlist), **Remove** instead of **Ignore**. **Rescan Folder** lets
switch-library-manager-web scan its folders, waits until it is done and reads the game anew: use it after you put
files in the folder of the game yourself. It needs an API key with the Editor role.

The three buttons at the end of a row of **Missing** are for that one update or DLC: **Download** its best release,
open **Interactive Search** at it, and **Ignore** it.

## Activity: Queue

![The Queue](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/queue.png)

What was sent to a download client and is not in your library yet: the release, its protocol, the client, the
indexer, its size, how far the download is and how long it still takes. The time left is what the download client
says at the speed of that moment; a download that is paused or waits its turn has none. The cross at the end of a row, or **Remove Selected**, takes it out of the queue
and asks what else to do:

![Removing from the queue](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/queue-remove.png)

See [After sending](After-sending).

## Activity: History

![The History](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/history.png)

What was sent, what arrived and what failed, newest first. The **i** at the end of a row opens the details: the
indexer, the protocol, the score, the download client and the message.

## Activity: Blocklist

![The Blocklist](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/blocklist.png)

Releases that are not offered or sent again: the ones you rejected and the downloads that failed. The cross takes a
release off the list, so it is offered again; the round arrow sends a failed one once more. **Clear** empties the list.

## Wanted

![Wanted > Missing](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/wanted.png)

Every game that misses an update or DLC. **Missing** shows them all, **Awaiting Choice** only the games with a release
to decide on. **Wishlist** shows the games that are not in your library yet, with **Add Game** in its toolbar and
**Remove** in each row: see [Wishlist](Wishlist).

| Toolbar | What it does |
|---|---|
| **Search All** | Searches every game that misses something by name now; on **Wishlist** only the games of the wishlist |
| **Search Selected**, **Download Selected**, **Ignore Selected** | Do it for the games you ticked |
| **Download All** | Sends the best release of every game that scores 9 or 10; bundles are left for a click of their own |
| **Sort** | By score, name, newest release, number of releases, updates behind, missing DLC or last search |
| **Filter** | All, Update Missing, DLC Missing, Awaiting Choice, Already Tried, In Queue, Ignored |

## Interactive Search

![Interactive Search](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/interactive-search.png)

Everything that was found for one game, per missing update or DLC: the score, the release, the indexer, the size and
when it was posted, each with **Download** and **Reject**. Under the name of a release is what NSWHunter made of it
and why. The line behind **Update** is the [version ladder](How-a-release-is-judged#the-version-ladder) of the game.

- **Download All** on top sends the best release of every update and DLC of the game that awaits your choice, and
  says how many that is. A DLC pack is left out: it would bring what the DLC themselves bring.
- **Ruled out** opens the releases that do not take part, with the reason; one can be downloaded anyway.
- The **search term** at the bottom searches with words of your own, for releases that are not named after the game.

## Settings

![Settings](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/settings.png)

An overview of the pages with settings. [Setting up](Setting-up) goes through them.

![Settings > Indexers](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/indexers.png)

Indexers, download clients and connections are cards: **+** adds one, a click on a card changes it, and a card says
whether its service answers.

![Settings > Media Management](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/media-management.png)

The pages with single settings have **Save Changes** in the toolbar. A field that takes a folder or a file of the
container has a button that opens the **File Browser**, to click through the folders instead of typing the path.

## System: Status

![System > Status](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/status.png)

**Health** says what does not work. **Services** lists the library, the list of updates, every indexer, download
client and connection, with what each last answered. **Disk Space** has the free and the total space of the disks
your config folder, your root folders and your finished downloads are on; folders on one disk share a row. With less
than 5 GB free where the library or the downloads are, Health warns. **About** has the version, the uptime and the
main settings.
**Test All** asks every service now.

## System: Tasks

![System > Tasks](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/tasks.png)

What runs by itself, how often, when it last ran, how long that took and when it runs next. The arrow at the end of a
row runs a task now. **Queue** lists the last twenty tasks that ran. See
[Searching and API limits](Searching-and-API-limits#the-tasks).

## System: Backup

![System > Backup](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/backup.png)

The backups of the settings and the state. **Backup Now** makes one; the name of a backup downloads it, and the two
buttons at the end of a row restore and delete it. See [Backups](Backups).

## System: Updates

![System > Updates](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/updates.png)

What changed in every version, with the installed one marked. See [Updating](Updating).

## System: Events and Log Files

![System > Events](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/events.png)

**Events** holds the last 1000 things NSWHunter did; it can be limited to warnings and errors, and searched.
**Log Files** lists the log files of the last days, to download.

## On a phone

![The panel on a phone](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/phone.png)

On a small screen the menu folds away behind the button on the top left, and wide tables scroll sideways.

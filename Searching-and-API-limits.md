NSWHunter searches in two ways: it looks at the newest posts of your indexers every round, and it searches every game
that misses something by name on a schedule. This page says what that costs your indexers.

- [A round](#a-round)
- [Searching by name](#searching-by-name)
- [How many API calls](#how-many-api-calls)
- [Searching by hand](#searching-by-hand)
- [The tasks](#the-tasks)

## A round

Every hour NSWHunter:

1. checks that the library, the indexers and the download clients answer;
2. reads the library from switch-library-manager-web;
3. does **one search without a search term** per indexer: the newest posts, held against everything that is missing;
4. searches the games whose turn it is by name;
5. sends what may go out by itself ([Automatic download](Automatic-download)), and follows the downloads.

If a round breaks, every page says so in a red bar, you get a notification (**On Health Issue**) and the health check
of the container turns red. If one game cannot be handled, it is left out and the rest of the round goes on; a yellow
bar says how many were left out.

## Searching by name

Every game that misses something is searched by name once per **Automatic Search** period, which you set on
**Settings > Media Management**: every 6, 12, 24 (default) or 48 hours. Games that are ignored or already in the
queue are skipped. Three games are searched at the same time.

- A game that misses something new (an update came out, or its last release failed) is searched in the next round.
- A game for which nothing new is found waits twice as long each time, up to a week. The newest posts are still held
  against it every round.

If the name of a game finds nothing for something it misses, NSWHunter searches in other ways right after that: the
name with "nsw", the title IDs of what is missing, and the name without its subtitle. At most four of these per game
per turn; the others take the next turns.

## How many API calls

A search by name costs **one API call per indexer per game**, and up to four more for a game whose name finds nothing.
With Prowlarr that is one call to Prowlarr, which asks each of its indexers.

The table is for one call per game at every period. As a game without news waits longer each time, it soon gets less.

| Games that miss something | Indexers | Every 6 hours | Every 24 hours | Every 48 hours |
|---|---|---|---|---|
| 10 | 2 | 40 per indexer per day | 10 | 5 |
| 40 | 3 | 160 | 40 | 20 |
| 100 | 3 | 400 | 100 | 50 |

Add 24 per day for the newest posts. If an indexer has a daily limit, choose 24 or 48 hours.

Three [environment variables](Environment-variables) spread the load further:

| Variable | What it does |
|---|---|
| `BACKLOG_PER_RUN` | At most this many games are searched by name per round; the rest follow in the next rounds |
| `SEARCH_DELAY_SECONDS` | The pause between two searches by name (default 3) |
| `SEARCH_BY_TITLE_ID` | Search every game by title ID too, also when its name finds releases; that doubles the calls |

## Searching by hand

| Where | What |
|---|---|
| The magnifier in a row of Wanted or Games, or **Search Game** on the page of a game | Searches that game now |
| **Search Selected** on Wanted | Searches the games you ticked |
| **Search All** | Searches every game that misses something now, not only the ones whose turn it is. It asks first |
| The search term in Interactive Search | Searches with words of your own. This does not count as the turn of the game |

## The tasks

![System > Tasks](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/tasks.png)

**System > Tasks** lists what runs by itself. Each can be run by hand.

| Task | How often | What it does |
|---|---|---|
| **Check Health** | Every round | Asks the library, the indexers and the download clients whether they answer |
| **Library Sync** | Every round | Reads the library and what it misses |
| **Rss Sync** | Every round | The newest posts of every indexer |
| **Search Missing** | Per game, every Automatic Search period | The searches by name |
| **Refresh Monitored Downloads** | Every 2 minutes, while something is in the queue | Asks the download clients how the downloads are doing |
| **Rescan Download Folder** | Every 2 minutes, while a finished download is not in your library yet | Asks the download clients once more and tries again to put every finished download in your library. With Delete Empty Folders in Download Folder on, it also removes the empty folders earlier downloads left. Only with [importing](Importing) on |
| **Refresh Version List** | Every day | Fetches the list of every update with its date |
| **Backup** | Every 7 days | See [Backups](Backups) |

By default NSWHunter looks for updates and for the DLC your library misses. Switch **Missing DLC** off on
**Settings > Media Management** to look for updates only.

![A game that misses an update and a DLC](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/game.png)

## Where it shows

- A game that misses DLC is on **Wanted**, also when its update is complete. The **Missing** column says how many.
- The page of a game and **Interactive Search** list every missing DLC on its own, with its own releases.
- **Filter > DLC Missing** on Wanted shows only those games.
- On **Games** the label **DLC Missing** is grey while DLC is not searched, and orange once it is.

## How a DLC release is judged

| What is in the title | Score |
|---|---|
| The title ID of the DLC | 10 |
| The name of the DLC | Usually 8 |
| Every DLC of the game ("All DLC", or "+ 12 DLC" for a game with 12) | Usually 8 |
| No DLC by name ("DLC Pack", "Season Pass") | Low, around 5: nothing says which DLC are in it |
| A "DLC Unlocker" | 3: a small file that opens DLC, which your library may not count as the DLC it misses |

If a game has several DLC with almost the same name ("In-Game Commentary - Dutch", "... - Spanish"), a release
belongs to the DLC it names best and is ruled out for the others. A release that names more than one DLC as a whole
counts for each of them, and is downloaded once.

## DLC packs

A release that names no DLC is listed once per game, under **DLC pack (for all missing DLC of this game)**. A pack is
not offered while every missing DLC of the game is already on its way: it would bring the same. The other way around,
the DLC of a game are covered while a pack is on its way.

A **DLC unlocker** is listed there too, as a kind of its own. It is never sent by automatic download or by Download
All: only with a click on that release.

## Ignoring

**Ignore** on a DLC, in Interactive Search or on the page of the game, takes that one DLC out of the search. The rest
of the game goes on.

Release names have no fixed format, so NSWHunter looks for three things anywhere in the title: which game it is,
which version, and what kind of release.

- [Which game, which version, what it is](#which-game-which-version-what-it-is)
- [The version ladder](#the-version-ladder)
- [The score](#the-score)
- [Ruled out](#ruled-out)
- [The order of releases](#the-order-of-releases)

![Interactive Search shows the score and the reason of every release](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/interactive-search.png)

## Which game, which version, what it is

| Question | How it is answered |
|---|---|
| **Which game** | A title ID (`0100ABCD0000A800`) is decisive. Otherwise the name of the game must be in the title as a whole. If a sequel number follows it (`Ember Halls II`), it is another game, and so is a longer name of another game in the list of all games (`Double Dragon Gaiden` is not `Double Dragon`; another edition, like `Special Edition`, is the same game). Other extra words make it a doubtful case |
| **Which version** | An internal number (`v131072`) is compared directly with the update you have and the latest one. A visible version (`v1.7.1`) is translated with the version ladder |
| **What it is** | DLC only, the base game (`v0`, `1.0.0`) and versions you already have are ruled out. A bundle (base game with update) stays a candidate, but ranks lower. For a game on the [wishlist](Wishlist) it is the other way round: the game itself and a bundle are wanted, an update or DLC alone is ruled out |

Nintendo numbers updates internally in steps of 65536: `v65536` is update 1, `v131072` update 2, `v720896` update 11.
The panel says "update 11".

## The version ladder

No single source has both the visible and the internal version number of an update. NSWHunter makes the link itself,
per game:

1. **The fixed point is your own version.** The library knows both numbers of the update you have, for example
   1.7.0 = update 10.
2. **Higher versions are later updates.** If release names contain a `v1.7.1`, that is the next update that is known:
   update 11.
3. **Without a fixed point the date sets the bottom rung.** A version that was first posted when update 10 was the
   latest, is update 10. Above that the order counts again.

The order is more reliable than the date: the lists of updates often add a new update weeks late. That is why
NSWHunter remembers every version that occurs in release names, also of releases that are ruled out.

Interactive Search shows the ladder of a game behind **Update**: "v1.7.0 = update 10 · v1.7.1 = update 11".

## The score

Each release gets a score from 1 to 10: the chance that the download is the right one. The score is the product of
three chances: that it is this game, that it is the latest update, and that it is an update and nothing else.

| Score | What it usually is |
|---|---|
| 10 | The title ID of the game and the internal version number of the latest update |
| 9 | The exact name with the internal version number, or a visible version that is derived through your own version as the latest update |
| 7-8 | The exact name; the version is derived from posting dates or from the numbering (1.0.35.0 = update 35) |
| 4-6 | An in-between version, a bundle, an update with a crack, extra words in the name, or no way to see which version it is |
| 1-3 | The name only resembles it, or there is no version in it |

What lowers the score:

| What | By |
|---|---|
| A bundle with the base game | ×0.75 |
| A crack | ×0.9 |
| Extra words in the name | ×0.5 instead of ×0.9 |
| A title without a platform | ×0.85 |
| An "update" as big as the whole game: the base game is probably included | ×0.75 |
| More than five times as big or as small as your own update | ×0.8 |

The reason is under every release in Interactive Search.

## Ruled out

Releases of a game that do not take part are under **ruled out** in Interactive Search, with the reason: another
platform, not newer than your own version, the base game. The arrow sends one anyway: you may know better.

Releases that an indexer filed under another console (PS4, Xbox, Wii and so on), that have another platform in the
name, or that are for the Switch 2, are always ruled out. So are PC releases and repacks: a title that does not name
the Switch, with a PC word in it (PC, Win64, GOG, Steam, Repack and so on) or by a group that releases for the PC only
(RELOADED, CODEX, ElAmigos, FitGirl, DODI and so on). A repacker of PC games (ElAmigos, FitGirl, GOGGames) or a
build date ("(build 19.11.2025)") anywhere in the title rules it out too, also when it names the Switch.

## The order of releases

Within a game the releases are ordered by score, then by age (newest post first), then by the priority of the
indexer. If the same release is on several indexers, the one from the indexer with the highest priority remains.

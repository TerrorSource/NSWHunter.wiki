By default NSWHunter sends nothing by itself: every release awaits your choice. On **Settings > Media Management** you
choose from which score the best release of a game is sent automatically.

![Settings > Media Management](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/media-management.png)

| Automatic Download | What is sent by itself |
|---|---|
| **Off** (default) | Nothing: you choose |
| **Score 10 only** | The title ID and the version number match |
| **From score 9** | Also: the name and the version are certain |
| **From score 8** or **7** | Also: the version is derived from dates or numbering |
| **From score 6** or **5** | Also doubtful cases |

The [score](How-a-release-is-judged#the-score) is the chance from 1 to 10 that a download is the right one.

## What it does and does not do

- Per game the **best** release is sent, once. If it fails, the next one gets its turn (see [After sending](After-sending)).
- **Bundles** (base game with update) are never sent by themselves, unless you set `AUTO_BUNDLES=true`.
- A game of the [wishlist](Wishlist) is never sent by itself, unless **Automatic Download for the Wishlist** is on. With it on, a game goes out right after it is added and searched, not in the next round.
- In a round, a release goes out right after its game was searched, not after the searches of every other game.
- Some groups post a usenet release a second time, as "...-FTP". If the ones without "-FTP" fail more often in your History, such a release waits for its second post, up to a day after it was posted. After that it goes out all the same. A click sends it at once.
- Per round at most 10 releases are sent (`MAX_GRABS_PER_RUN`), so a mistake stays small.
- If an indexer does not give the NZB or torrent of a release (a limit, HTTP 429), that release is tried again in the next round and the others still go out. If the download client refuses, nothing more is sent in that round.
- A release that goes out by itself in the next round is marked **automatic** in Interactive Search.
- What you **ignore** is never sent.

Both variables are in [Environment variables](Environment-variables).

## Advice

Start with **Off** and watch for a few days whether the scores match how updates are named on your indexers. **From
score 9** is careful. **From score 7** also takes releases whose version is derived, which is right most of the time
and wrong now and then.

Switch on the notification **On Grab** to hear what was sent by itself; see
[Notifications](Notifications-and-Telegram).

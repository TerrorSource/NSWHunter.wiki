## Does NSWHunter download games?

It does not download anything itself. It searches the indexers you set up for **updates and DLC of games that are
already in your library**, and hands what you choose to your own download client. For those the base game is ruled
out. It only looks for a game itself when you put it on its wishlist with **Add Game**: see [Wishlist](Wishlist).
NSWHunter contains no games, keys or copyrighted content.

## What do I need to run it?

A running [switch-library-manager-web](https://github.com/DeLFuS77/switch-library-manager-web), at least one indexer
(or Prowlarr), a download client, and Docker. See [Installation](Installation).

## Do I need Prowlarr?

No. A Newznab or Torznab indexer can be added directly. With Prowlarr you add all its indexers at once and their
priorities count.

## Does it work for the Switch 2?

No. Only the first Nintendo Switch. Releases for the Switch 2 are ruled out on purpose.

## Is it safe to let it download by itself?

It is off by default. Start with it off, look at the scores for a few days, and then choose a careful level. See
[Automatic download](Automatic-download).

## Why is nothing found for a game?

- The indexer may file Switch releases where NSWHunter does not look: check the **Categories** of the indexer.
- The release may not be named after the game. Search with words of your own in **Interactive Search**.
- There may simply be none yet. The game is searched again every Automatic Search period, and the newest posts are
  looked at every hour.

## Why is a release ruled out?

Open **Interactive Search** and then **ruled out**: every release says why (another platform, not newer than your
version, the base game). You can download it anyway. See [How a release is judged](How-a-release-is-judged).

## Why does a game stay on Wanted after its download finished?

NSWHunter waits until your **library** has the update. That takes a scan of switch-library-manager-web, and the files
have to end up in a folder the library reads. See [After sending](After-sending).

## Can NSWHunter put the downloads in the right folder?

Yes, if you switch it on: see [Importing](Importing). It works as Completed Download Handling does in Sonarr and
Radarr, with root folders.

## How many API calls does it cost my indexer?

One per round for the newest posts, and one per game per search by name, or a few when its name finds nothing. See
[Searching and API limits](Searching-and-API-limits#how-many-api-calls).

## Can I use it without a login?

No. The panel holds the keys of your indexers and download clients, so it always has a login.

## Why does my browser warn about the certificate?

You switched HTTPS on without a certificate of your own, so NSWHunter made one itself. Nobody vouches for it, which
is what the browser says; the connection is encrypted all the same. See [Security](Security#https).

## Where is everything kept?

| In `/config` | What |
|---|---|
| `settings.json` | The settings, with their keys and passwords |
| `state.json` | What was found, sent, rejected and ignored |
| `history.json` | The Events and the History |
| `sessions.json` | Who is logged in (only hashes) |
| `logs/` | A log file per day |
| `covers/` | The small pictures of the games |
| `certs/` | The certificate NSWHunter made itself, if you use it |
| `backups/` | The backups, unless you chose another folder |

## How do I start over?

Stop the container, delete `state.json` and `history.json` in the config folder and start it again. The settings stay; everything that
was found and decided is forgotten.

## I forgot my password, or lost my phone

See [First login](First-login#forgot-your-password).

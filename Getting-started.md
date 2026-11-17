From installing NSWHunter to updates that arrive by themselves, in about fifteen minutes. Every step links to the page
that explains it in detail.

## 1. Install it

NSWHunter is one Docker container. Follow [Installation](Installation): take the compose file, fill in two folders and
start it. You need three things that already run:

- **[switch-library-manager-web](https://github.com/DeLFuS77/switch-library-manager-web)**, which knows your library
  and what it misses;
- **an indexer**, or Prowlarr with your indexers in it;
- **a download client**: NZBGet or SABnzbd for usenet, qBittorrent, Transmission or uTorrent for torrents.

Open `http://<address of your server>:3033` in a browser.

## 2. Log in

The first start makes up a password and writes it to the log of the container. Log in as `admin` with it and choose a
password of your own. See [First login](First-login).

![The first login: choosing a password of your own](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/first-login.png)

## 3. Connect the three things

The panel opens on **Settings > Connect** and says in a bar what is missing. Fill in, as [Setting up](Setting-up)
describes:

| Where | What |
|---|---|
| **Settings > Connect** | The address of switch-library-manager-web and an API key |
| **Settings > Indexers** | Your Prowlarr, or a Newznab or Torznab indexer |
| **Settings > Download Clients** | Your download client |

Every window has a **Test** button that tries what you typed without saving it.

## 4. Let a round run

A round starts by itself once everything is filled in, and then every hour. It reads the library, looks at the newest
posts of your indexers, and searches every game that misses something by name. **Update All** on the Games page starts
one now.

The first round can take a while with a big library: every game is searched once. The foot of the menu says what
NSWHunter is doing.

## 5. Read Wanted

![The Wanted page](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/wanted.png)

**Wanted** lists every game that misses an update or DLC, one row per game:

- **Missing**: which update you have and which is the latest, and how many DLC are missing.
- **Best Release** and **Score**: the best release that was found, and the chance from 1 to 10 that it is the right one.
- **Status**: Awaiting Choice, In Queue, Already Tried, Nothing Found, Not Searched or Ignored.

## 6. Send a release

The three small buttons at the end of a row:

| Button | What it does |
|---|---|
| Magnifier | **Automatic Search**: search this game on your indexers now |
| Person | **Interactive Search**: everything that was found, to choose from |
| Arrow | **Download** the best release |

![Interactive Search](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/interactive-search.png)

In **Interactive Search** every release has its score and the reason for it. Read a few before you trust the scores:
[How a release is judged](How-a-release-is-judged) explains them.

## 7. Follow it

A sent release is in **Activity > Queue** until your library has it. Then the game leaves Wanted by itself and the
release is in **Activity > History**. If a download fails, the next release gets its turn. See
[After sending](After-sending).

## 8. Let it run by itself

Once the scores match how updates are named on your indexers:

- [Automatic download](Automatic-download) sends the best release of a game by itself, from the score you choose.
- [Notifications](Notifications-and-Telegram) tell you what was sent, what arrived and what failed.
- [DLC](DLC) is searched too when you switch it on.
- [Importing](Importing) puts a finished download in the folder of its game, so it does not depend on where your
  download client leaves it.

## 9. Lock it down and back it up

- [Security](Security): two-step login and HTTPS are optional, and worth it if the panel can be reached from outside
  your home.
- [Backups](Backups): one is made every week; give them a password, because a backup holds all your keys.

What happens to a release once it was handed to a download client, until your library has it.

- [Following a download](#following-a-download)
- [The waiting time](#the-waiting-time)
- [Removing from the queue](#removing-from-the-queue)
- [When a download fails](#when-a-download-fails)
- [Hide Failed Downloads](#hide-failed-downloads)

![Activity > Queue](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/queue.png)

## Following a download

NSWHunter asks the download clients every two minutes how the sent releases are doing. That works with NZBGet,
SABnzbd, qBittorrent, Transmission and uTorrent. A torrent that is seeding counts as downloaded.

| What the download client says | What NSWHunter does |
|---|---|
| Busy or in its queue | Waits, however long it takes. The Queue shows how far the download is |
| Failed | The release goes on the Blocklist as **Download Failed**, and the next one gets its turn at once |
| Downloaded | If [importing](Importing) is on, the files are put in the folder of their game. switch-library-manager-web is asked to scan, and the library is read again |
| Downloaded, but not in the library after the waiting time | You get a notification, and the Queue says "Downloaded, not seen in your library". No next release is sent: the folder of your download client apparently does not reach the library |
| Put in the folder of its game by [importing](Importing), and still not in the library after the waiting time | It leaves the Queue as **Not Recognised** and you get a notification. The release counts as tried, and the next one gets its turn. See [Importing](Importing#when-the-library-still-misses-it) |
| Does not know the release | After the waiting time it counts as not arrived: it goes on the Blocklist and the next one gets its turn |

A client that does not answer is not concluded from: its downloads are left as they are.

With **the download client of Prowlarr** there is no status at all, and only the waiting time counts.

Once the update or DLC is in your library, the item leaves Wanted by itself and the History says **Arrived**.

## The waiting time

**Wait for the Library** on **Settings > Media Management** is how long a sent release may take to show up in your
library: 30 minutes (default), 60 minutes, 2, 6 or 24 hours. While the download client is still downloading, the
clock does not run.

Scanning on request only works if the API key of switch-library-manager-web has the **Editor** role. With **Read
only** NSWHunter waits for the library's own scan, so give it a longer waiting time.

## Removing from the queue

![Removing from the queue](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/queue-remove.png)

The cross at the end of a row, or **Remove Selected**, asks what to do:

| Choice | What it does |
|---|---|
| **Remove from Download Client** | Takes the download and its files out of the download client too |
| **Add Release to Blocklist** | Keeps this release from being offered or sent again |

Without either, NSWHunter only forgets that the release was sent: the item awaits your choice again and the download
client keeps the download. What went through the download client of Prowlarr can only be removed in that client itself.

## When a download fails

A failed download is on **Activity > Blocklist** with the reason, and in the History. On the Blocklist:

- the **round arrow** sends the release once more;
- the **cross** takes it off the list, so it is offered again;
- the **i** shows the details.

You get a notification if the trigger **On Download Failure** is on.

## Hide Failed Downloads

**Hide Failed Downloads** on **Settings > Media Management** is on by default. With it on:

- failed downloads stay out of the lists: there is no "failed" label on Wanted and on the page of a game, and they are
  not listed in Interactive Search;
- the same usenet release is not offered again when another indexer has it too, or when it is posted again under the
  same name. It is the same post, and would fail the same way. A torrent with that name is still offered.

Failed downloads stay on **Activity > Blocklist** and in the History. Taking one off the Blocklist lets the release
be offered again.

With it off, a row says how many downloads failed, Interactive Search lists them with **Try again**, and the same
release from another indexer gets its turn.

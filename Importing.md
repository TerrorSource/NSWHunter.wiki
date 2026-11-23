NSWHunter can put a finished download in the folder of its game in your library, as **Completed Download Handling**
does in Sonarr and Radarr. It is off until you switch it on, and without it NSWHunter touches no files of your games.

- [What it does](#what-it-does)
- [Setting it up](#setting-it-up)
- [Which folder](#which-folder)
- [Paths that differ per container](#paths-that-differ-per-container)
- [Usenet and torrents](#usenet-and-torrents)
- [When it cannot be done](#when-it-cannot-be-done)
- [Manual Import](#manual-import)
- [When the library still misses it](#when-the-library-still-misses-it)

![Importing and Root Folders, under Settings > Media Management](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/root-folders.png)

## What it does

1. NSWHunter sends a release to your download client, as always.
2. When the download is finished, the download client says where it is.
3. NSWHunter takes the Switch files in it (NSP, NSZ, XCI, XCZ) and puts them in the folder of their game, which is
   named by the **Folder Name Template**. A Switch file with one more ending, such as `game.nsp.hdf`, comes in
   without it, as `game.nsp`. A download that holds no Switch file but a RAR archive (`game.rar` with `game.r00` and
   on, or `game.part1.rar` and on) is unpacked first: some releases have a RAR inside the RAR, and a download client
   unpacks only once. It is unpacked in a hidden folder and moved next to the archive when it is complete, so a half
   unpacked file is never imported. An archive that cannot be unpacked is not tried again until it changes.
4. It asks switch-library-manager-web to scan. Once the library has the update or DLC, the game leaves Wanted.

Nothing is ever overwritten, and nothing is written outside a root folder. Files keep the names they came with:
switch-library-manager-web renames them, if you let it.

## Setting it up

### 1. Give the container the folder of your media

NSWHunter has to see the folder your download client downloads to, and the folder of your library. If both are in
one folder on your server, as the guides for Sonarr and Radarr advise, that is one line under `volumes`, with the
same path your other containers use:

```yaml
    volumes:
      - /path/to/nswhunter/config:/config
      - /path/to/data:/data
```

With the same path as in your download client, nothing has to be translated: the download client says
`/data/usenet/...`, and that is where the files are here too. Your library is then something like
`/data/media/games/switch`.

If the two are in different folders, give each its own line. Any path on the right of the colon will do, as long as
it is not `/config`.

The user of the container (the `user:` line, or `PUID` and `PGID`) has to be able to write in these folders.
NSWHunter never changes their owner.

### 2. Add a root folder

**Settings > Media Management > Root Folders > Add Root Folder** opens the **File Browser**: click through the
folders of the container to the folder of your library, like `/data/media/games/switch`, and **Ok** adds it.

![The File Browser](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/file-browser.png)

In the File Browser a click on a folder opens it, `..` goes to the folder above, and typing in the box narrows the
list to what starts like it.

Only without a Folder Name Template there is a second thing to fill in: the **Path in Switch-library-manager-web**,
if that container has the same folder under another path.

The table shows the free space of every root folder. Removing one only makes NSWHunter forget it: the folder stays.

### 3. Check the template

Under **Settings > Media Management > Importing**:

| Setting | What |
|---|---|
| **Import Completed Downloads** | On by default. Switch it off if your download client puts the files in your library itself |
| **Folder Name Template** | The folder of a game in the root folder. Use the folder name template of **Organize** in switch-library-manager-web. The default is `{TITLE_NAME} [{TITLE_ID}]` |

If you changed something, **Save Changes**.

Each usenet download client has **Completed Download Handling** in its own form (Settings > Download Clients), as in
Radarr. Both are on by default:

- **Remove Completed**: after a download was put in your library, it is taken out of the download client too, with what
  is left of its files.
- **Remove Failed**: a download that failed is taken out of the download client, with its files. NZBGet leaves the
  folder of such a download on the disk: NSWHunter deletes it. That is its working folder (`Game.#1213`, named after
  the id of the download) and the folder of the same name among the finished downloads, where NZBGet may have put files
  already; never another folder. The next release gets its turn either way.

A torrent is never removed: it goes on seeding.

**Cleanup File Extensions** (under File Management): once the Switch files of a download were moved to your library,
these files are removed from the folder it came from. The default is
`.nfo, .jpg, .jpeg, .png, .sfv, .txt, .url, .par2, sample`: an ending like `.nfo`, or a word like `sample`, which also
takes the files in a folder `Sample`. The parts of a RAR archive (`.rar`, `.r00` to `.r99`) go too: a Switch file came
out of the folder, so the archive was unpacked, by the download client or by you. A Switch file is never removed, nor
anything of a torrent. Empty: nothing is removed.

**Delete Empty Folders in Download Folder** is on by default too: after the files of a download were moved to your
library, the folder it came from is removed if nothing is left in it, with the empty folders inside it. A folder that
still holds a file that is not in Cleanup File Extensions stays as it is. The folder all your downloads are in is never removed, and neither
is the folder of a torrent, whose files stay there to go on seeding. With this on, the task **Rescan Download Folder**
also removes the empty folders that earlier downloads left: only a folder without a single file in it, and not one
that changed in the last ten minutes.

Try it with one download first, and look where the file ended up.

## Which folder

The **Folder Name Template** names the folder of a game in the root folder. A game of the [wishlist](Wishlist) gets a new
folder by it, in the first root folder.

| Placeholder | Value |
|---|---|
| `{TITLE_NAME}` | The name of the game |
| `{TITLE_ID}` | The title ID of the game |

With the default, `{TITLE_NAME} [{TITLE_ID}]`, the update and the DLC of *Some Game* go in:

```
/data/media/games/switch/Some Game [0100ABCD0000A000]/
```

- **A folder that already has the title ID in its name is the folder of the game**, whatever name is around it. So if
  your library wrote the name a little differently, no second folder is made.
- A new folder is only made when the root folder has none for the game. Its name is cleaned the way
  switch-library-manager-web cleans it: without the characters a disk refuses (`/ \ ? % * : ; = | " < >`), and with
  the spaces one by one.
- The template needs `{TITLE_NAME}` or `{TITLE_ID}`, and is the name of one folder, without a slash.
- The game itself, from a bundle, goes nowhere: your library has it already. It stays in the download.
- A file with the title ID of another game in its name goes nowhere either: it stays in the download. A
  "Double Dragon Gaiden" update is no update of "Double Dragon", whatever the release was sent for.

What a file is, is read from the title ID in its name. A file without one is taken for what the download was sent
for.

### Without a template

With the template emptied, NSWHunter follows where the library says the files of a game are:

| What was downloaded | Where it goes |
|---|---|
| An update | Next to the newest update the game has. If it has none: next to the game itself |
| A DLC | Next to the DLC the game has. If it has none: next to the game itself |

That keeps a library with `Updates` and `DLC` folders inside the folder of a game in that shape. It needs the
**Path in Switch-library-manager-web** of the root folder if the two containers have the library under different
paths.

## Paths that differ per container

Two programs can have the same folder under different paths. NSWHunter then has to be told.

| What differs | Where to say it |
|---|---|
| Switch-library-manager-web has the library under another path than this container | Nothing, with a Folder Name Template. Without one: **Path in Switch-library-manager-web** of the root folder |
| The download client has its downloads under another path than this container | **Remote Path** (as the download client names the folder) and **Local Path** (the same folder in this container, which the File Browser can fill in) of the download client, under Settings > Download Clients |

## Usenet and torrents

| | What happens to the file |
|---|---|
| **Usenet** (NZBGet, SABnzbd) | It is moved. On the same disk that takes no time; to another disk it is copied and then removed |
| **Torrents** (qBittorrent, Transmission, uTorrent) | It is linked: one file in two places, taking the space of one. If the two folders are on different disks it is copied. The torrent goes on seeding, and is never removed |

The download client of Prowlarr does not say where its downloads are, so what went through it cannot be imported.

## When it cannot be done

The Queue then says **Downloaded, import failed**, with the reason under the release and a button to try again. It
is also tried again by itself every few minutes, and you get a notification (On Download Failure) once.

After you put something right yourself, like unpacking an archive by hand, **System > Tasks > Rescan Download
Folder** tries every finished download again at once. **System > Events** then says how many were put in your
library, and why the others were not. If the folder of a download is somewhere NSWHunter cannot find by itself,
[Manual Import](#manual-import) lets you point at it: the folder button next to the button to try again.

| The Queue says | What to do |
|---|---|
| ... is not there in this container | The download folder is not a volume of the container, or under another path than the download client names. Add the volume, or fill in Remote Path and Local Path |
| ... is gone: it was removed or moved after the download | The folder of the download is not there, but the folder above it is: the download was deleted or moved by hand. Download it again with Retry, bring the files in with Manual Import, or remove it from the Queue |
| There are no Switch files in ... | The message says what the folder holds. Parts of an archive (`.rar`, `.r00`) that NSWHunter could not unpack: the message says why (a missing volume, a password). Let your download client unpack, or unpack it by hand and run the task Rescan Download Folder. An empty folder: its files were moved already |
| ... no longer has this download in its list | The download was taken out of the history of the download client, and no folder named after the release was found where its other downloads are. Move the files by hand, and remove the download from the Queue |
| ... is not in a root folder | Only without a Folder Name Template: the files of this game are in a folder that no root folder covers. Add that folder as a root folder, or fill in its Path in Switch-library-manager-web |
| ... is there already, with another size | A file with that name is in the folder of the game. Nothing is overwritten: look which of the two you want |
| NSWHunter may not write ... | The user of the container has to own the library and the download folder, or be in their group |
| There is no root folder yet | Add one under Settings > Media Management |

## Manual Import

![Manual Import](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/manual-import.png)

For a download NSWHunter cannot find or did not send itself. **Manual Import** is in the toolbar of the page of a
game, and in the Queue next to a download that could not be put in your library.

1. Choose a folder or a single file in the File Browser.
2. A window lists the Switch files that would be moved, and the folder of the game they go to.
3. **Import** moves them, and switch-library-manager-web is asked to scan.

- A file that has the title ID of another game in its name is left where it is, and so is the game itself.
- Nothing is overwritten, and nothing is taken out of a root folder.
- Done from the Queue, that download counts as put in your library from then on.
- With **Delete Empty Folders in Download Folder** on, the folder you chose is removed if nothing is left in it.

## When the library still misses it

A download can be put in the folder of its game without bringing what the library misses: the wrong version in a
release, or a DLC unlocker that the library does not count as the DLC. If the library scanned on request after the
import and still misses it when the waiting time (**Wait for the Library**) is over, the download leaves the Queue.
History then says **Not Recognised**, and you get a notification once.

- The files stay where they were put, and the release is not put on the Blocklist.
- The release counts as tried: it is not sent again by itself, and the next release gets its turn.
- If switch-library-manager-web refuses to scan on request (an API key with only "Read only"), NSWHunter cannot know
  whether the library has seen the files. The download then stays in the Queue as "Downloaded, not seen in your
  library".

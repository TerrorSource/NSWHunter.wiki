What to look at first: **System > Status** says what does not work, and **System > Events** what happened.

- [The container does not start](#the-container-does-not-start)
- [I cannot open the panel](#i-cannot-open-the-panel)
- [I cannot log in](#i-cannot-log-in)
- [A service does not answer](#a-service-does-not-answer)
- [A red or yellow bar on every page](#a-red-or-yellow-bar-on-every-page)
- [Nothing is found, or the wrong thing](#nothing-is-found-or-the-wrong-thing)
- [A download does not arrive](#a-download-does-not-arrive)
- [HTTPS does not work](#https-does-not-work)
- [Asking for help](#asking-for-help)

![System > Status](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/status.png)

## The container does not start

Read its log: **Containers > nswhunter > Logs** in Portainer, or `docker logs nswhunter`.

| The log says | What to do |
|---|---|
| `/config cannot be written by user 1000:1000` | Make that user the owner of the folder on your server: `chown -R 1000:1000 <folder>`. Or change the `user:` line to the owner of the folder. If nothing is mounted at `/config`, add that volume |
| `Warning: /backup cannot be written` | The same for the backup folder. The container runs, but makes no backups |
| `PUID and PGID must be numbers` | Fill in numbers, not names |
| `settings.json is damaged and cannot be read` | The file is left as it is, so nothing is lost. Repair it, or put `settings.json` from a backup in its place (a backup is a zip with that file in it). To start with empty settings, rename the file |
| Nothing, and the image cannot be pulled | The package of the image is private: give your server a login for `ghcr.io`. See [Installation](Installation#the-image) |

## I cannot open the panel

| What you see | What to do |
|---|---|
| The browser cannot connect | Is port 3033 published (`- 3033:3033`), and not taken by something else on the server? |
| "NSWHunter does not answer to the name ..." | You opened it by a domain name. Open it by its IP address and add the name under **Settings > General > Host Names**, or set `PANEL_HOSTS` in the compose file if you cannot reach the IP address. See [Security](Security#host-names) |
| "This request comes from another site" | A reverse proxy changes the host name on the way. Let it pass the `Host` header on unchanged |

## I cannot log in

| What you see | What to do |
|---|---|
| "Too many wrong logins" | Wait as long as it says: up to 15 minutes |
| The made-up password does not work | It only works until you chose your own. It is in the log of the container at every start until then |
| My password is refused, or I forgot it | Put an empty file named `reset-password` in the config folder and restart the container: a new password is in the log, with your username. See [First login](First-login#forgot-your-password) |
| The code of my app is refused | Check the time of your phone and of the server. Codes are made from the time |
| I lost my phone | The same file: it also switches two-step login off |

## A service does not answer

The card of an indexer, a download client or the library says what it last answered, and **Test** in its window
tries again.

- **Use the address of your server, not `localhost` or `127.0.0.1`.** Inside the container those are the container
  itself.
- A wrong key or password is said as such. Fill it in again: an empty field keeps the old one.
- If you changed the address, the key has to be filled in again. It is never sent to another address than the one it
  was saved for.
- A Prowlarr that answers but finds nothing: check its own indexers, and the **Categories**.

## A red or yellow bar on every page

| Bar | Meaning |
|---|---|
| Red: "The last round did not finish" | A round broke. **System > Events** has the error. The next round tries again |
| Yellow: "The last round left out ..." | One game or release could not be handled; the rest went on. Events says which |
| Yellow: "NSWHunter is not set up yet" | The library, an indexer or a download client is missing. See [Setting up](Setting-up) |
| Red, with the name of a service | That service does not answer |

## Nothing is found, or the wrong thing

- Open **Interactive Search** for the game. **Ruled out** shows the releases that were seen and why they do not
  count.
- Search with words of your own there, if releases are not named after the game.
- A wrong score: the reason is under the release. [How a release is judged](How-a-release-is-judged) explains it.
- Set **Log Level** to **Trace** to see every release that was judged, with the verdict, in the log file.

## A download does not arrive

| What the Queue says | What to do |
|---|---|
| Queued or Downloading for a long time | Look in your download client |
| "Downloaded, waiting for the library" | switch-library-manager-web has not seen it yet. Let it scan, or give its API key the Editor role so NSWHunter can ask for a scan |
| "Downloaded, import failed" | [Importing](Importing#when-it-cannot-be-done) is on and could not put the files in the folder of the game. The reason is under the release |
| "Downloaded, not seen in your library" | The files did not end up where the library reads. Let NSWHunter put them there with [importing](Importing), or: Check the category and the folder of the download client against the folders of switch-library-manager-web |

"The download link points into your own network": the indexer gave a link, or a link that leads on, to an address in
your own network that is not the address of an indexer in the settings. NSWHunter does not follow it, so a hostile
indexer cannot make it call other services of your network. If the indexer runs in your network and its links use
another address than the one in its settings, put that address in the settings.

A download that failed is on **Activity > Blocklist** with the reason. See [After sending](After-sending).

## HTTPS does not work

- **System > Status** has a line **HTTPS** that says whether it is on, or why not.
- Is the port published by the container (`- 3443:3443`)?
- A certificate of your own has to be a PEM file in a volume of the container, readable for the user of the container.
- A browser warning with the certificate NSWHunter made itself is expected. See [Security](Security#https).

## Asking for help

[Report a problem](https://github.com/TerrorSource/NSWHunter/issues) with:

- the version (**System > Status**);
- what you did and what happened;
- the lines of **System > Events** around that moment, or the log file of the day (**System > Log Files**) with
  **Log Level** on **Debug**.

> [!WARNING]
> Read a log before you post it, and take out addresses and names you do not want to share. Never post
> `settings.json` or a backup: they hold your keys and passwords.

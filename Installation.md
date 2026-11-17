NSWHunter runs as one Docker container. You need a running [switch-library-manager-web](https://github.com/DeLFuS77/switch-library-manager-web), at least one indexer (or Prowlarr) and a download client.

## With Docker Compose

Take [docker-compose.yml](https://github.com/TerrorSource/NSWHunter/blob/main/docker-compose.yml) from the repository. In Portainer: **Stacks > Add stack** and paste it. Change three things:

| Line | What to fill in |
|---|---|
| The `/path/to/...` folder under `volumes` | A folder on your server for `/config`: the settings, the state and the backups of both |
| `user: "1000:1000"` | The user and group the container runs as |
| `TZ=Etc/UTC` | Your time zone, like `Europe/Amsterdam`. The log and the panel use it |

The folder has to belong to the user of the `user:` line. Make it first:

```bash
mkdir -p /path/to/nswhunter/config
```

```bash
chown -R 1000:1000 /path/to/nswhunter/config
```

If `/config` cannot be written, or nothing is mounted there, the container says so in its log and stops.

`/config` is where NSWHunter keeps its own files, as Sonarr and Radarr do. `/data` is left free for the folder of
your media: see [Importing](Importing).

### Coming from a version before 3.11

Before version 3.11 the settings were in `/data`. That keeps working: if they are found there, they are used from
there, and the log says so. To move, change the volume in your compose file so the same folder is mounted at
`/config` instead of `/data`. Nothing has to be copied.

The panel is on port 3033: `http://<address of your server>:3033`. Go on with [First login](First-login).

## What the compose file does

- **Never root.** With `user:` the container never has root rights, and `cap_drop: ALL` takes away every capability.
- **Read-only.** The file system of the container cannot be written; only the folders you mount and a `/tmp` in memory can.
- **`no-new-privileges`.** Nothing in the container can get more rights than it started with.

### Starting as root instead

If you would rather have the container make the folders its own, leave out the `user:` line, set `PUID` and `PGID` under `environment`, and add four capabilities:

```yaml
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - DAC_OVERRIDE
      - SETGID
      - SETUID
    environment:
      - PUID=1000
      - PGID=1000
```

The container then starts as root, makes `PUID`:`PGID` the owner of the config folder and of its own files in it, drops all root rights and runs NSWHunter as that user.

## More folders, for importing

To have finished downloads put in the folder of their game, the container also needs the download folder and your
library as volumes. See [Importing](Importing).

## Ports

| Port | For |
|---|---|
| 3033 | The panel over HTTP. Always on |
| 3443 | The panel over HTTPS. Only when you switch HTTPS on (see [Security](Security)); add `- 3443:3443` under `ports` then |

## The image

| Tag | What it is |
|---|---|
| `latest` | The newest build of the main branch |
| `X.Y.Z` (like `3.6.0`) | Exactly that version |
| `X.Y` (like `3.6`) | The newest version of that line |

The images are built for `linux/amd64` and `linux/arm64`.

If the package of the image is private, your server needs a login for `ghcr.io` to pull it: a GitHub username and a token with the `read:packages` scope. In Portainer: **Registries > Add registry > Custom**, with URL `ghcr.io`.

## Health

The container has a health check: it is healthy as long as the last round did not break. The address `/health` answers without a login, with status 200 or 503, for a monitor of your own.

Pull the image again and start the container anew. In Portainer that is **Pull and redeploy** on the stack. On the
command line, in the folder of your compose file:

```bash
docker compose pull
```

```bash
docker compose up -d
```

- The settings and the state are in `/config` and stay.
- Logins stay too: nobody has to log in again after an update.
- **System > Updates** in the panel shows which version runs and what changed in every version. It does not look for
  newer versions: the [releases](https://github.com/TerrorSource/NSWHunter/releases) page has them.

![System > Updates](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/updates.png)

## Which tag

| Tag | What you get |
|---|---|
| `latest` | The newest build, also between releases |
| `X.Y` (like `3.6`) | The newest version that starts with it: `3.6.1`, `3.6.2` and so on |
| `X.Y.Z` (like `3.6.0`) | Exactly that version, until you change the tag yourself |

## Going back

Change the tag to the version you had and start the container again. A backup made by the older version can be put
back in it; see [Backups](Backups). NSWHunter makes a backup every week, and **Backup Now** before an update takes a
second.

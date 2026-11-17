A backup holds the settings, with their keys and passwords, and the state: what was found, sent, rejected and
ignored. NSWHunter makes one by itself every week.

- [Automatic backups](#automatic-backups)
- [Encrypting backups](#encrypting-backups)
- [Putting a backup back](#putting-a-backup-back)
- [Moving to another server](#moving-to-another-server)

![System > Backup](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/backup.png)

## Automatic backups

| Setting (Settings > General > Backups) | Default | What |
|---|---|---|
| **Folder** | `/backup` | Where the backups are kept. `/backup` is the volume of that name; if the container has none, they are kept in the folder `backups` of the config folder. A relative path is under the config folder |
| **Backup Password** | none | With a password the backups are encrypted |
| **Interval** | 7 days | Between two automatic backups |
| **Retention** | 28 days | Automatic backups older than this are removed |

**System > Backup** lists them. **Backup Now** makes one by hand; such a backup stays until you delete it. The name
of a backup downloads it.

A backup is named like `nswhunter_backup_scheduled_v3.6.0_2026.03.25_04.00.00.zip`: scheduled or manual, the version
that made it, and when.

## Encrypting backups

A backup holds every key and password of your settings. Without a backup password it is a plain zip: whoever has the
file has your keys. With a **Backup Password** every new backup is encrypted (AES-256, the key made from your password)
and gets `.enc` behind its name.

> [!WARNING]
> Keep the password somewhere else too. Without it an encrypted backup cannot be opened, by NSWHunter or anything else.

- Backups made before you set the password stay as they are. Delete them, or make new ones.
- An encrypted backup can only be put back by NSWHunter, not opened with a zip program.

## Putting a backup back

The round arrow at the end of a row puts a backup back. It asks first, then replaces the settings and the state at
once, without a restart.

- An encrypted backup is opened with the backup password of the settings. If that is another one by now, the panel
  asks for the password the backup was made with.
- The login comes from the backup too: the username, the password and the two-step login of that moment.

## Moving to another server

1. **Backup Now**, and download the backup.
2. Install NSWHunter on the new server and log in.
3. Put the file in the backup folder of the new container.
4. **System > Backup**, and restore it.

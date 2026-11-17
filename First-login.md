At the first start NSWHunter makes the user `admin` with a password it makes up, and writes both to the log of the container:

```
==============================================================
  Log in to the panel on port 3033 with
    username: admin
    password: 4mZ0-example-Qx7
  You have to choose a password of your own at the first login.
==============================================================
```

![The first login: choosing a password of your own](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/first-login.png)

Open the panel and log in with them. The panel then lets you do one thing: choose a password of your own (at least 8 characters) and, if you want, another username.

- Until you have done that, the lines are in the log at every start, with the same password.
- After that they are gone and the made-up password no longer works.
- The password is only written to the output of the container: not to the log files and not to the Events page.

In Portainer the log is under **Containers > nswhunter > Logs**. On the command line:

```bash
docker logs nswhunter
```

## Nothing is set up yet

After the first login the panel opens on **Settings > Connect** and says in a yellow bar what is missing. Go on with [Setting up](Setting-up).

## Forgot your password

Put an empty file named `reset-password` in the config folder (the folder on your server that is `/config` in the
container) and restart the container:

```bash
touch /path/to/nswhunter/config/reset-password
```

NSWHunter then makes up a new password and writes it to the log, as at the first start, **with your username**.
Log in with it and choose a password of your own. The file is removed by itself, everyone who was logged in is
logged out, and every other setting stays as it was.

## Lost the phone of your two-step login

The same file does this too: it also switches two-step login off. Set it up again under **Settings > General**. See
[Security](Security).

## Not sure what your username is

The log of the container says it when a password is made up, and it is in `settings.json` in the config folder, as
`PANEL_USER`.

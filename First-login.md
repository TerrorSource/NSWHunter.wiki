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

Stop the container, remove the line `PANEL_PASSWORD` from `/data/settings.json` and start it again. NSWHunter makes up a new password and writes it to the log, as at the first start.

## Lost the phone of your two-step login

Stop the container, remove the line `TOTP_SECRET` from `/data/settings.json` and start it again. Logging in then takes the password alone; set two-step login up again under **Settings > General**. See [Security](Security).

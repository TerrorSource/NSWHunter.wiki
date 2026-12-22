How the panel is locked, and the locks you can add. Everything on this page is under **Settings > General**.

- [The login](#the-login)
- [Two-step login](#two-step-login)
- [HTTPS](#https)
- [Host names](#host-names)
- [Sessions](#sessions)
- [Keys and passwords of your services](#keys-and-passwords-of-your-services)
- [The container](#the-container)
- [Reaching the panel from outside your home](#reaching-the-panel-from-outside-your-home)

![The login, two-step login and HTTPS, under Settings > General](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/security.png)

## The login

The panel always has a login. It has a login screen of its own; the browser shows no pop-up.

- The first start makes up a password that has to be changed at the first login. See [First login](First-login).
- Only a hash of the password is kept (scrypt). The username and the password are changed under **Security**,
  and only with your **Current Password**: saving that page for something else never changes the login, also not
  when a password manager filled in its fields.
- A login lasts 30 days, in a cookie that scripts cannot read and that other sites cannot send.
- **After 5 wrong logins** from one address it has to wait: 30 seconds, and twice as long after every next wrong one,
  up to 15 minutes.
- A new password logs every other browser out.

## Two-step login

Optional. With it, logging in takes your password and a six-digit code of an authenticator app on your phone (Google
Authenticator, Aegis, 1Password, Bitwarden and the like).

![Setting up two-step login](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/two-step.png)

1. **Settings > General > Authenticator App > Set Up**, right under Current Password.
2. Scan the QR code with the app, or type the key into it.
3. Fill in the code the app shows, and **Switch On**.

- A code works once, and for about a minute around the moment it is shown.
- Wrong codes have to wait like wrong passwords.
- **Switch Off** takes a code too.
- The time of your phone and of the server have to be right: codes are made from the time.

Lost your phone? See [First login](First-login#lost-the-phone-of-your-two-step-login): an empty file named
`reset-password` in the config folder switches it off at the next start.

## HTTPS

Optional. By default the panel speaks HTTP, which is usual inside a home network. With **Enable HTTPS** it also
listens on a port of its own (3443 by default); HTTP keeps working.

| Setting | What |
|---|---|
| **Enable HTTPS** | On or off. It goes on and off without a restart |
| **HTTPS Port** | The port in the container. The container has to publish it: add `- 3443:3443` under `ports` |
| **Certificate Path** | A PEM file with your certificate, in a volume of the container, like `/config/certs/panel.pem` |
| **Certificate Key Path** | The PEM file with its key. Empty if the key is in the same file |

**Without a certificate of your own** NSWHunter makes one itself and keeps it in the folder `certs` of the config folder. The connection is
encrypted all the same, but your browser warns once, because nobody vouches for that certificate. The host names of
the panel are in it. It lasts more than two years, and a start of the container makes a new one when it has less than a
month left.

A certificate that cannot be used is refused when you save. If it breaks later (the file is gone, for example),
HTTPS goes off, HTTP stays, and **System > Status** says why.

A login made over HTTPS is kept apart from one made over HTTP and is never sent over HTTP, so a browser logs in once
on each.

## Host names

The panel answers to an IP address and to names that only exist inside a home network (`nas`, `nas.local`,
`nas.lan`). Any other name is refused. That keeps a website from reaching the panel through your browser by pointing
a name of its own at your server.

If you open the panel by a domain name, behind a reverse proxy for example, fill that name in under **Host Names**
(several separated by commas), or in the [variable](Environment-variables) `PANEL_HOSTS` of the container. The names in the variable always
work, so use that one if you can only reach the panel by that domain name.

## Sessions

**Sessions** lists the browsers that are logged in: which browser, from which address, since when, and when it was
last used. The cross logs one out; **Log Out All Other Sessions** logs out every browser but the one you are using.

## Keys and passwords of your services

- They never go back to the browser. An empty field in a form means: keep what is there.
- A key or password is only sent to the address it was saved for. If you change an address, you fill in its key again.
- The **API Key** under **Settings > General** is the one exception: it is shown, so you can copy it to Prowlarr. With
  it Prowlarr can only add, change and remove indexers, nothing else. Empty the field and save for a new one.
- They are in `settings.json` in the config folder, readable for the user of the container only, and in every backup. Give the
  backups a password: see [Backups](Backups).
- The page runs only its own script, loads nothing from elsewhere, and cannot be shown inside another page.

## The container

With the compose file of the repository the container never is root, cannot write its own file system, and has no
capabilities. See [Installation](Installation#what-the-compose-file-does).

## Reaching the panel from outside your home

NSWHunter is made for a home network. If you open it to the internet:

- use HTTPS: your own reverse proxy with a real certificate, or the HTTPS of the panel;
- switch two-step login on;
- fill in the domain name under **Host Names**;
- consider a VPN to your home instead, which needs none of this.

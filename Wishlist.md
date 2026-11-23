NSWHunter can also look for a game that is not in your library yet: the games of your wishlist.

- [Adding a game](#adding-a-game)
- [Adding a list](#adding-a-list)
- [The wishlist of switch-library-manager-web](#the-wishlist-of-switch-library-manager-web)
- [What is looked for](#what-is-looked-for)
- [When it is found](#when-it-is-found)
- [When it is in your library](#when-it-is-in-your-library)
- [Removing a game](#removing-a-game)

## Adding a game

**Add Game** is in the toolbar of **Wanted > Wishlist** and of the **Games** page. Fill in the name of the game and click
**Search**: NSWHunter looks the name up in the list of all Switch games of switch-library-manager-web, and shows the games
that have every word of it in their name, each with its picture, title ID and release date. Games that are not out yet are
in it too. Click **Add** next to the right one.

NSWHunter fetches that list once a week (`TITLEDB_TITLES_URL`, see [Environment variables](Environment-variables)). If the
list has no game of that name, or could not be fetched, NSWHunter searches your indexers by the name and shows the games of
the releases it found by the title ID in their names, with how many releases name each one.

If you know the title ID, fill it in below the list and click **Add by Title ID**. The name comes from the list of all
games; for a title ID it does not know, the name in the search field is the name of the game.

A game that is in your library already, or on the wishlist already, has no **Add** button. A game for the Switch 2 is
never shown and cannot be added.

## Adding a list

**Add a List** at the bottom of Add Game takes several games at once: one per line, as a name, a title ID, or a title ID
with the name after it. Click **Add All**.

- A name is added when exactly one game of the list of all games has it, or when only one game matches it at all.
- A line that cannot be added says why, for example that two games match the name, and stays in the box: put it right and
  click **Add All** again, or look the game up with **Search by Name**.
- At most 50 lines at a time. The games that were added are searched one after the other, with the pause between two
  searches by name.

## The wishlist of switch-library-manager-web

switch-library-manager-web has a wishlist of its own: the hearts on its Missing Games page. With **Use Wishlist from
Switch-library-manager-web** on (Settings > Connect, the library; on by default), NSWHunter looks for those games too,
together with its own wishlist. It reads that wishlist each time it reads the library. This needs version 2.0.22 or
later of switch-library-manager-web; an older version has no wishlist to read, and nothing changes.

Such a game is added and removed in switch-library-manager-web, with the heart: its **Remove** button here is greyed
out. A game you take off the wishlist there leaves the wishlist here without a notification. A game for the Switch 2 is
left out.

## What is looked for

The game is on **Wanted > Wishlist**, with its picture, when it was added, its status and the best release that was found.
It is not on **Missing**, which is about the games of your library; while a release awaits your choice it is on **Awaiting
Choice** too. It is searched like any other game: in the searches by name, and in the newest posts of your indexers.

- **Not Released Yet**: the game is not out yet. NSWHunter searches for it all the same.
- **Nothing Found**: nothing was found under this name. Releases are not always named after the game: **Interactive
  Search** can search with other words, like a shorter name.
- Rest the pointer on **Last Search** to see when the next automatic search is.

A release of the game itself scores high, and so does a bundle of the game with its update or DLC: both hold the game.
An update or DLC on its own is ruled out, as is a release for another platform, the PC or the Switch 2. Also ruled out
are a demo, a release under 20 MB (too small for a whole game: broken or a fake; **Minimum Size of a Game** in
**Settings > Media Management**), a release that does not say it is for the Switch (NSW, Switch, eShop, NSP, XCI or a title ID), and one that
fits a longer name of another game in the list of all games: "Double Dragon Gaiden" is not "Double Dragon". Another
edition of the same game ("Special Edition", "Complete", "Deluxe") is not another game. A release that names
neither update nor DLC is probably the game, and scores a little lower; one with a version above 1.0.0 and no word
"update" can be an update, and scores lower still. See [How a release is judged](How-a-release-is-judged).

## When it is found

The first time releases are found for a game of the wishlist, a notification says so, with the best release and its score
(trigger **On Manual Interaction Required**, see [Notifications and Telegram](Notifications-and-Telegram)). With **Choose
in Telegram** on, the question with **Download** and **Reject** says so instead.

A whole game is never sent by itself: it waits for your click, also when [Automatic download](Automatic-download) is on.
Switch on **Automatic Download for the Wishlist** in **Settings > Media Management** to let it go like an update, when its
score is high enough; a bundle then only goes when bundles may go too.

## When it is in your library

[Importing](Importing) puts the files in a folder of their own in the first root folder, named by the **Folder Name
Template**. Without a template the game has nowhere to go, and importing says so. After an import NSWHunter asks
switch-library-manager-web to scan.

When switch-library-manager-web has the game, it leaves the wishlist by itself. The History says so, and so does a
notification (trigger **On Arrival**). Its updates and DLC are searched at once, and from then on looked for like those of
every other game.

## Removing a game

**Remove** in its row of the wishlist, or in the toolbar of the page of the game, stops looking for it. What was found for it goes too. A game that
is in the queue has to come out of the queue first. A game of the wishlist of switch-library-manager-web is removed
there.

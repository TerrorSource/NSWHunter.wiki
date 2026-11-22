NSWHunter can also look for a game that is not in your library yet: the games of your wishlist.

- [Adding a game](#adding-a-game)
- [What is looked for](#what-is-looked-for)
- [When it is in your library](#when-it-is-in-your-library)
- [Removing a game](#removing-a-game)

## Adding a game

**Add Game** is in the toolbar of **Wanted > Wishlist** and of the **Games** page. Fill in the name of the game and click **Search**: NSWHunter
searches your indexers by that name, and shows the games of the releases it found, by the title ID in their names,
with how many releases name each one. Click **Add** next to the right one.

Releases that name no title ID cannot be shown that way. If you know the title ID, fill it in below the list and click
**Add by Title ID**; the name in the search field is then the name of the game.

A game that is in your library already, or on the wishlist already, has no **Add** button. A game for the Switch 2 is
never shown and cannot be added.

## What is looked for

The game is on **Wanted > Wishlist**, with when it was added, its status and the best release that was found. It is
not on **Missing**, which is about the games of your library; while a release awaits your choice it is on **Awaiting
Choice** too. It is searched like any other game: in the searches by name, and in the newest posts of your indexers.

A release of the game itself scores high, and so does a bundle of the game with its update or DLC: both hold the game.
An update or DLC on its own is ruled out, as is a release for another platform or the Switch 2. A release that names
neither update nor DLC is probably the game, and scores a little lower; one with a version above 1.0.0 and no word
"update" can be an update, and scores lower still. See [How a release is judged](How-a-release-is-judged).

[Automatic download](Automatic-download) treats it as an update: it is sent by itself when its score is high enough,
and a bundle only when bundles may go too.

## When it is in your library

[Importing](Importing) puts the files in a folder of their own in the first root folder, named by the **Folder Name
Template**. Without a template the game has nowhere to go, and importing says so.

When switch-library-manager-web has the game, it leaves the wishlist by itself. From then on its update and DLC are looked
for like those of every other game.

## Removing a game

**Remove** in its row of the wishlist, or in the toolbar of the page of the game, stops looking for it. What was found for it goes too. A game that
is in the queue has to come out of the queue first.

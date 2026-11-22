NSWHunter searches your indexers for the Switch updates and DLC that your library misses, and sends them to your
download client. It reads what is missing from [switch-library-manager-web](https://github.com/DeLFuS77/switch-library-manager-web),
judges every release it finds, and shows the result in a web panel laid out like Sonarr and Radarr. It runs as one
Docker container.

> [!IMPORTANT]
> NSWHunter contains **no games, no keys and no copyrighted content**. It searches the indexers **you** set up and
> hands what **you** choose to your own download client. It looks for updates and DLC of games that are already in
> your library, and for the games you add to its list yourself, and only for the first Nintendo Switch.

![Wanted: every game that misses an update or DLC, with the best release that was found](https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/wanted.png)

<table>
  <tr>
    <td width="50%" align="center"><img src="https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/games-posters.png" alt="Games, as a wall of pictures" width="100%"><br><sub>Games, as a wall of pictures</sub></td>
    <td width="50%" align="center"><img src="https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/game.png" alt="The page of one game" width="100%"><br><sub>The page of one game</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/interactive-search.png" alt="Interactive Search: every release with its score and the reason" width="100%"><br><sub>Interactive Search: every release with its score and the reason</sub></td>
    <td width="50%" align="center"><img src="https://raw.githubusercontent.com/wiki/TerrorSource/NSWHunter/images/queue.png" alt="The Queue: what was sent to a download client" width="100%"><br><sub>The Queue: what was sent to a download client</sub></td>
  </tr>
</table>

<sub>The games, covers, release names and indexers in the screenshots are made up.</sub>

## Start here

| | |
|---|---|
| [Getting started](Getting-started) | From installing to updates that arrive by themselves, step by step |
| [Installation](Installation) | The container, its folders, its ports and the image |
| [First login](First-login) | The made-up password of the first start, and choosing your own |
| [Setting up](Setting-up) | The library, an indexer and a download client |
| [Features](Features) | Everything NSWHunter does |
| [Tour of the panel](Tour-of-the-panel) | Every page, with a screenshot and what it is for |

## Guides

- [How a release is judged](How-a-release-is-judged): which game, which version, and the score from 1 to 10
- [Automatic download](Automatic-download): letting releases be sent by themselves, from a score you choose
- [After sending](After-sending): following a download, removing it, and what happens when it fails
- [Importing](Importing): having a finished download put in the folder of its game, with root folders as in Sonarr and Radarr
- [Searching and API limits](Searching-and-API-limits): how often is searched, and what that costs your indexers
- [DLC](DLC): missing DLC and DLC packs
- [Notifications and Telegram](Notifications-and-Telegram): Telegram, Discord and Apprise, and choosing a release in Telegram
- [Security](Security): the login, two-step login, HTTPS, host names, sessions and the container
- [Backups](Backups): automatic backups, encrypting them and putting one back
- [Environment variables](Environment-variables): everything that can be set outside the panel

## Help

- [FAQ](FAQ) · [Glossary](Glossary): title ID, update, bundle, score, round...
- [Updating](Updating) · [Troubleshooting](Troubleshooting)
- [Report a problem or ask for a feature](https://github.com/TerrorSource/NSWHunter/issues)

## Thanks

- [switch-library-manager-web](https://github.com/DeLFuS77/switch-library-manager-web) by DeLFuS77, which knows what your
  library misses and is where NSWHunter gets its list, its pictures and its list of updates
- [blawar's titledb](https://github.com/blawar/titledb), the second source of the list of updates
- [Sonarr](https://sonarr.tv) and [Radarr](https://radarr.video), whose panels this one follows, and
  [Prowlarr](https://prowlarr.com)

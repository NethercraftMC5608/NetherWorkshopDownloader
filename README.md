# NetherWorkshopDownloader 6

Paste the link of a Steam Workshop item or collection. The app downloads it and installs it into your game.

**[Download the latest version](https://github.com/NethercraftMC5608/NetherWorkshopDownloader/releases/latest)** for Windows, Mac and Linux, or [join the Discord](https://discord.gg/bs9TMxMJk9) for help and news.

![The app after installing a collection of 35 Arma 3 mods](app.png)

## What it does

- **Items and collections:** a collection is shown as a list with the progress of every mod.
- **Many mods at once:** up to 12 mods install at the same time.
- **Installs into the game:** it finds your Steam games and suggests the right mods folder. You can also choose your own.
- **Update all:** checks every mod you installed, and only downloads the files that changed.
- **Pause, resume, uninstall:** right-click a mod or a collection. Uninstalling only deletes files that the app put there.
- **Updates itself:** a button appears when there's a new version.

You don't need Steam or a Steam account to download. Discord login is optional and gives you higher limits.

## Get started

1. Download the file for your system:

   | System | File |
   |---|---|
   | Windows 10 and 11 | `NetherWorkshopDownloader-windows-x64.exe` |
   | Mac (Apple chip or Intel) | `NetherWorkshopDownloader-macos.dmg` |
   | Linux (Ubuntu 22.04, Debian 12, Fedora 39 or newer) | `NetherWorkshopDownloader-linux-x64` |

2. Open it. The app isn't signed, so your system warns you the first time. The [release page](https://github.com/NethercraftMC5608/NetherWorkshopDownloader/releases/latest) explains what to do.
3. Paste a Workshop link and press **Download**. The first time you use a game, the app asks for its mods folder.

You may still have to enable the mods in the game or its launcher.

## Games

These games need special handling, and the app takes care of it:

| Game | What the app does |
|---|---|
| Garry's Mod | Unpacks the `.gma` addons |
| Left 4 Dead 2 | Installs the `.vpk` files |
| RimWorld, Don't Starve Together | Uses the folder names the game expects |
| Project Zomboid | Installs every mod inside an item |
| Hearts of Iron IV, Stellaris, Crusader Kings, Europa Universalis and other Paradox games | Creates the `.mod` file for the launcher |

For other games, each mod gets its own folder inside the one you choose.

Steam gives the mods of some games only to people who own the game. Those work if one of the server's Steam accounts owns it. **Games** in the app shows which ones those are.

## Speed

| Collection | SteamCMD | NetherWorkshopDownloader 6 |
|---|---|---|
| 15 mods, 489 MB | 32.5 s | **4.9 s** |
| 14 mods, 810 MB | 31.1 s | **10.0 s** |

Measured on one Mac, with mods that were already on the server. The first download of a collection takes longer. Single mods take about as long as with SteamCMD, Valve's command-line downloader.

## How it works

The server gets a mod from Steam once and stores it in Cloudflare R2. Everyone after that downloads the stored copy, until the mod is updated or the storage is full.

You don't wait for the server to finish: the app downloads each part as soon as it's ready. Every part is checked before it's installed.

## Limits

The server is shared, so there are limits for each person:

| In 24 hours | New downloads from Steam | Mods the server already has |
|---|---|---|
| Not logged in | 10 GB | 50 GB |
| Logged in with Discord | 50 GB | 100 GB |

Discord accounts younger than 30 days have the limits of the first row. The server also has a limit for the whole month. When that is reached, downloads stop for everyone until the next month.

## Privacy

If you log in with Discord, the server saves your Discord ID, your name, when you last used it and how much you downloaded. It never gets your email address or password. If you don't log in, your address is only saved as a hash, to count the limit.

## Questions

**Is it free?** Yes.

**Is it open source?** No, the source code isn't in this repository.

**It freezes or closes by itself. What can I do?** [Open an issue](https://github.com/NethercraftMC5608/NetherWorkshopDownloader/issues) and add what `crash.txt` says. On Windows it's in `%LOCALAPPDATA%\workshop-lan`, and on a Mac in `~/Library/Application Support/workshop-lan`.

**What happened to version 5 and NetherSpider?** Version 6 is a new program and doesn't use them.

## Contact

Questions and legal requests: NetherServerHosting@protonmail.com

Not affiliated with Valve or Steam. Mods belong to their authors. Follow Steam's terms of service when you use this app.

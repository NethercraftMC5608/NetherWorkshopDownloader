# Nether Workshop Downloader 6 🚀
# Download Big Workshop Mods/Collections faster and more efficiently than steam using Nether API!

<img width="912" height="864" alt="image" src="https://github.com/user-attachments/assets/d8b7b849-ba46-4d95-acc1-145d9d65f42a" />

Welcome to **Nether Steam Workshop Downloader**, A desktop client for the Steam Workshop. Paste the URL of an item or a collection, press Download, and it is downloaded, verified and installed into the right mods folder. It is a single program with no installer.


## [Join the community on Discord — for support, updates, and exclusive stuff.](https://discord.gg/bs9TMxMJk9)

---

## Features

- **Items and collections:** collections are shown as a tree with overall and per-item progress.
- **Direct install:** finds your Steam games and their mods folders, or lets you choose a folder per game.
- **Pause, resume, retry:** interrupted downloads continue from the parts that are already there.
- **Update all:** checks every installed mod and downloads only the files that changed.
- **Compressed transfers:** shows both the downloaded and the unpacked size.


## How it works

**Parallel downloads (with fully custom downloader)** Content arrives as Zstandard-compressed packs of up to 16 MB. Up to 24 packs are downloaded at once over reused connections, shared between up to 12 installs. Decompression has its own limit, to keep memory use down.

**Streaming installs.** The client doesn't need the complete list of packs to begin. It asks for new ones while it downloads, and fetches each as soon as it is available.

**Verification.** Every pack is checked against its SHA-1 before it is written. When a download resumes, packs already on disk are checked and skipped.

**Delta updates.** Installed files are hashed and compared with the new version. Unchanged files are reused through copy-on-write clones on macOS and hard links on Windows, so they take no extra download.

**Safe installs.** Mods are assembled in a work folder next to the destination, then moved into place. If replacing the old version fails, it is restored. File names are checked so nothing can be written outside the mods folder.

---


## 🔒 Whats different about Nether Workshop Downloader than other downloaders?

While other downloaders only download anonymous mods, and have private accounts locked in a paywall. Nether Workshop Downloader is a community driven project that allows you to download any workshop mod on steam whether its anonymous or non anonymous.


## How many games are there?
Supports about 40 games as of now, more would be added in the future.
Please be patient :)

## Is this free?
Absolutely free, you don't need to pay anything for it at all. However donations would be helpful in funding servers. But im doing this only for the convenience of you and myself.

## Performance

Collections install about 3 to 6 times faster than with SteamCMD, Valve's own command-line downloader. Single mods take about as long as with SteamCMD.

### Collections

| Collection | SteamCMD | NetherWorkshopDownloader 6 | |
|---|---|---|---|
| 15 mods, 489 MB | 32.5 s | 4.9 s | 6.6 times faster |
| 14 mods, 810 MB | 31.1 s | 10.0 s | 3.1 times faster |

These mods were already on the server. The first time anyone downloads a collection, the server has to get it from Steam: that took 9 seconds for the first one (14 of its 15 mods) and 14 seconds for the second.

### Single mods

| Mod | SteamCMD | NetherWorkshopDownloader 6 |
|---|---|---|
| Wiremod, 21 MB | 1.8 s | 2.6 s |
| VJ Base, 82 MB | 2.5 s | 3.1 s |
| SProps, 381 MB | 3.4 s | 4.6 s |
| Vanilla Expanded Framework, 22 MB | 6.7 s | 3.8 s |

SteamCMD's times don't include starting it and logging in, which adds about 4 seconds each time it runs.

### Why collections are faster

- **Many mods at once:** up to 12 mods install at the same time, and they share up to 24 downloads.
- **No waiting for the whole mod:** the app downloads each part as soon as the server has it.
- **Steam is only asked once:** after the first download, a mod comes from Cloudflare R2 until it's updated or removed from storage.
- **Updates reuse files:** files that didn't change aren't downloaded again.

For a single small mod, most of the time goes into looking it up and getting the first part, so there is little to gain.
## 🛠️ Getting Started

1. **Download**: Grab the latest release from our Releases page.
2. **Install**: Follow the setup instructions in the installer.
3. [**Join the Community**: Get support, updates, and exclusive content on our Discord server.](https://discord.gg/bs9TMxMJk9)
4. **Search & Download**: Launch the tool, search for a game or mod, and let NetherSpider do the rest!

---

## 💸 Support the Project

Your donations help keep the tool free and running smoothly, Even $1 makes a difference!

**Donate Now**\
Thanks to all the donators, really appreciate you fr :) ❤️

---

**Need help?**\
Join our Discord community for support and updates.

---

## 🤝 Contributing

We’re a community-driven project! Want to help?

- **Report Bugs**: Submit issues on our GitHub Issues page.
- **Suggest Features**: Share your ideas on Discord.
- **Donate**: Keep the proxies running with a small contribution.

---
## Built with

Rust · reqwest · Zstandard · SHA-1 · rustls

## 📜 Disclaimer

Nether Workshop Downloader is not affiliated with Valve or Steam. Use this tool responsibly and in accordance with Steam’s terms of service. For educational use, teaching steam API functions.<img src="https://github.com/user-attachments/assets/7501716d-dff2-4ff6-a17e-1113495d80d5" width=50px>

---

## 🌐 Connect with Us

- [**Discord**: Join our community for support and updates.](https://discord.gg/bs9TMxMJk9)
- **GitHub**: Star this repo and follow along!
- **Donate**: Support the project.
**Please report any legal inquiries or feedback to this email: NetherServerHosting@protonmail.com**


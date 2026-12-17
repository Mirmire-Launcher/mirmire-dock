<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <img src="logo-light.svg" width="420" alt="Mirmire Dock">
  </picture>
</p>

<p align="center"><b>Your game library on your computer, and what goes on each handheld.</b><br>
The desktop companion to <a href="https://github.com/Mirmire-Launcher/mirmire">Mirmire</a>, the retro game launcher for Android.</p>

<p align="center">
  <a href="https://github.com/Mirmire-Launcher/mirmire-dock/releases/latest"><img src="https://img.shields.io/github/v/release/Mirmire-Launcher/mirmire-dock?include_prereleases&label=latest&color=FFB84D&labelColor=0B1326" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-Apple%20silicon-FF795D?labelColor=0B1326&logo=apple&logoColor=white" alt="macOS on Apple silicon">
  <img src="https://img.shields.io/badge/Windows-10%2B-FF795D?labelColor=0B1326" alt="Windows 10 or later">
  <img src="https://img.shields.io/badge/Linux-.deb-FF795D?labelColor=0B1326&logo=linux&logoColor=white" alt="Linux, as a .deb">
</p>

<p align="center">
  <a href="https://github.com/Mirmire-Launcher/mirmire-dock/releases/latest"><b>⬇ Download</b></a>
  &nbsp;·&nbsp;
  <a href="https://mirmire-launcher.github.io/mirmire-dock/"><b>🌅 Website</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Mirmire-Launcher/mirmire"><b>🎮 Mirmire</b></a>
</p>

![Mirmire Dock's library in the Blue Console theme: the best-rated games with their art, each tagged with the handhelds it is on](screenshots/library.jpg)

| A handheld at a glance | Live from the handheld |
|:-:|:-:|
| ![A Retroid Pocket 5's page: its photo, battery, hardware, and what fills its storage](screenshots/device.jpg) | ![The handheld's processor, graphics, memory, storage, temperature and battery, with ways to free up space](screenshots/tools.jpg) |
| **Mirmire's settings, from your desk** | **Your consoles** |
| ![Mirmire's settings on the handheld, with tabs for Mirmire, its emulators and RetroArch](screenshots/settings.jpg) | ![The consoles in the library, each with how many games it has](screenshots/consoles.jpg) |
| **Backups of each handheld's setup** | **Keeps itself up to date** |
| ![Backups of Mirmire's settings, grouped by handheld, each ready to restore](screenshots/backups.jpg) | ![Settings › About: Dock's version, that it is up to date, and the credits](screenshots/about.jpg) |

## What it does

| | |
|---|---|
| 📚 **Your library** | Point it at your game folders, on this computer or on a server (SMB, SFTP, FTP, WebDAV or RomM). Covers, details, versions and regions, as on the handheld. |
| 🎮 **Your handhelds** | Pair a device on the same Wi-Fi with a six-digit code. Switch on the consoles and collections it should have and press Sync: it gets them, and Dock asks before anything is removed. |
| 💾 **Saves and BIOS** | Back up a device's saves, sync saves and BIOS files with your storage, and choose which save to keep when two differ. |
| 🗂 **Collections** | Your own, and smart ones that fill themselves: top rated, most played, never played, or rules of your own. Drag one onto a device. |
| ⚙️ **Settings and backups** | Change Mirmire's settings, its emulators and RetroArch's settings for each console. Back up a device's settings and put them on another. |
| 🔄 **Updates** | Update Mirmire and, from [EmuHub](https://getemuhub.app), the emulators on a device. The device asks before anything is installed. |
| 📱 **A new device** | Scan a code to get Mirmire on it, or install it over a USB cable. |
| 🏆 **Achievements** | What you unlocked lately on RetroAchievements, and which games have achievements. |

Dock never moves, renames or deletes anything in your library. On a handheld it changes only what you choose, and
removes only games it copied there itself.

## Download

From the [latest release](https://github.com/Mirmire-Launcher/mirmire-dock/releases/latest), the file for your system:

| System | File |
|---|---|
| macOS on Apple silicon (M1 or newer) | `Mirmire-Dock-…-macOS.dmg` |
| Windows 10 or 11 | `Mirmire-Dock-…-Windows.msi` |
| Linux on 64-bit Intel or AMD: Ubuntu 24.04 or Debian 13 or newer, and those based on them, such as Mint 22 | `Mirmire-Dock-…-Linux.deb` |

On each handheld you need **Mirmire 1.6.15 or later** ([download](https://github.com/Mirmire-Launcher/mirmire/releases/latest)).
Dock pairs with Mirmire 1.6.13 and 1.6.14 too, but can do less with them: device details, backups and Mirmire updates need 1.6.14, emulator updates from EmuHub 1.6.15, and setting up native ports 1.6.17.

### Opening it the first time

Dock isn't signed by Apple or Microsoft yet, so both warn the first time you open it.

- **macOS:** open the `.dmg` and drag Mirmire Dock to Applications. Open it; when macOS says it can't check the app,
  choose Done, then go to **System Settings › Privacy & Security**, scroll down and choose **Open Anyway**. macOS also
  asks whether Dock may find devices on your local network: allow it, or Dock can't see your handhelds.
- **Windows:** when *Windows protected your PC* appears, choose **More info**, then **Run anyway**.
- **Linux:** `sudo apt install ./Mirmire-Dock-*-Linux.deb`, then open Mirmire Dock from your apps menu, under Games.

### Pairing a handheld

Both need to be on the same network. In Dock, choose **Pair a Device…**; on the handheld, accept the request in
Mirmire and check that both show the same six-digit code. The handheld copies games from your storage itself, so it
needs the same library in Mirmire.

## Privacy

Dock talks to your handhelds and your servers on your own network. Passwords stay in your system's own store
(Keychain, Windows' protected storage, or your desktop's keyring), and a handheld never sends Dock its passwords.
Artwork and achievements are looked up online only when you ask. Once a day Dock asks GitHub whether there is a newer
Dock; you can turn that off in **Settings › About**.

## Licence

Mirmire Dock is free to use, on as many computers as you like. It isn't open source: [LICENSE.txt](LICENSE.txt) says what
you may do with it. The open-source software inside it is listed, with its licences, in Dock's **Settings › About**.

## Questions and problems

Open an [issue on Mirmire](https://github.com/Mirmire-Launcher/mirmire/issues) and say it's about Dock, with your system and the version from Dock's release.

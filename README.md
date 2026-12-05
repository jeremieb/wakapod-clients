<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://doc.wakapod.app/static/logo-dark.svg">
    <img src="https://doc.wakapod.app/static/logo-light.svg" alt="Wakapod" height="56">
  </picture>
</p>

<p align="center">
  <strong>Wakapod on small devices.</strong><br>
  Start an episode on your phone or computer, pick up your handheld, and keep listening.
</p>

<p align="center">
  <a href="https://github.com/jeremieb/wakapod-clients/releases/latest"><strong>Download the latest release</strong></a>
  ·
  <a href="https://doc.wakapod.app">Documentation</a>
  ·
  <a href="https://wakapod.app">wakapod.app</a>
</p>

---

This repository publishes the Wakapod clients for alternative devices. Each one plays the episode you are
listening to in Wakapod, and syncs your position, listening time, and saved episodes with your other Wakapod apps.

| Client | Device | Download | Guide |
|---|---|---|---|
| **Wakapod for Playdate** | Playdate | `Wakapod-Playdate-X.Y.Z.pdx.zip` | [Playdate client](https://doc.wakapod.app/playdate/) |
| **Wakapod for NextUI** | TrimUI Brick, TrimUI Smart Pro (NextUI) | `Wakapod-NextUI-tg5040-X.Y.Z.zip` | [NextUI client](https://doc.wakapod.app/nextui/) |

All clients share one version number: every [release](https://github.com/jeremieb/wakapod-clients/releases) holds
the files of each client built for that version, with its own section of the release notes.

## What you need

- A Wakapod account.
- A device connected to Wi-Fi.
- Episodes are streamed, nothing is stored on the device. MP3 episodes only.

## Sign in

Every client signs in the same way, without typing a password on the device:

1. Open Wakapod on the device. It shows a short code.
2. On your phone or computer, open [wakapod.app/link](https://wakapod.app/link), sign in, and enter the code.
3. After a few seconds the device shows the episode you are listening to.

If nothing is playing yet, start an episode in Wakapod on another device: it shows up on the handheld.

## Wakapod for Playdate

Download `Wakapod-Playdate-X.Y.Z.pdx.zip` from the [latest release](https://github.com/jeremieb/wakapod-clients/releases/latest),
then upload it on your [Playdate account sideload page](https://play.date/account/sideload/) and download it on the
Playdate from **Settings > Games**. You can also unzip it and copy `Wakapod.pdx` into the `Games` folder in disk mode.

| Control | Action |
|---|---|
| **A** | Play or pause |
| **Menu > Save** | Save the episode to your favorites, or remove it |
| **Menu > Stats** | Show your listening stats |
| **Menu > Sign out** | Sign out of Wakapod on this Playdate |

[Full Playdate guide →](https://doc.wakapod.app/playdate/)

## Wakapod for NextUI

Download `Wakapod-NextUI-tg5040-X.Y.Z.zip` from the [latest release](https://github.com/jeremieb/wakapod-clients/releases/latest),
unzip it at the root of the SD card (it adds `Tools/tg5040/Wakapod.pak`), then open **Tools > Wakapod**.

| Button | Action |
|---|---|
| **A** | Play or pause |
| **Left** or **L1** | Back 15 seconds |
| **Right** or **R1** | Forward 30 seconds |
| **Y** | Save the episode to your favorites, or remove it |
| **SELECT** twice | Sign out |
| **B** or **MENU** | Quit (playback pauses and your position is saved) |

`Wakapod.pak.zip` in each release is the same pak, for the NextUI Pak Store. The `pak.json` at the root of this
repository describes it for the store.

[Full NextUI guide →](https://doc.wakapod.app/nextui/)

## Updating

Download the new release and install it the same way. You stay signed in.

## Help

Questions or problems: see the [Wakapod documentation](https://doc.wakapod.app), or open an
[issue](https://github.com/jeremieb/wakapod-clients/issues) in this repository.

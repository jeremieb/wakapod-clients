<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://doc.wakapod.app/static/logo-dark.svg">
    <img src="https://doc.wakapod.app/static/logo-light.svg" alt="Wakapod" height="56">
  </picture>
</p>

<p align="center">
  <strong>Wakapod for Mac, and on small devices.</strong><br>
  Start an episode on your phone or computer, pick up your Mac, handheld or e-reader, and keep listening.
</p>

<p align="center">
  <a href="https://github.com/jeremieb/wakapod-clients/releases/latest"><strong>Download the latest release</strong></a>
  ·
  <a href="https://doc.wakapod.app">Documentation</a>
  ·
  <a href="https://wakapod.app">wakapod.app</a>
</p>

---

This repository publishes Wakapod for Mac and the Wakapod clients for alternative devices. They sync your position,
listening time, and saved episodes with your other Wakapod apps.

| Client | Device | Download | Guide |
|---|---|---|---|
| **Wakapod for Mac** | Mac (macOS 26.6 or later) | `Wakapod-macOS-X.Y.Z.dmg` | [Mac app](https://doc.wakapod.app/mac/) |
| **Wakapod for Playdate** | Playdate | `Wakapod-Playdate-X.Y.Z.pdx.zip` | [Playdate client](https://doc.wakapod.app/playdate/) |
| **Wakapod for NextUI** | TrimUI Brick, TrimUI Smart Pro (NextUI) | `Wakapod-NextUI-tg5040-X.Y.Z.zip` | [NextUI client](https://doc.wakapod.app/nextui/) |
| **Wakapod for KOReader** | E-readers running KOReader (playback on some Kobo models only) | `Wakapod-KOReader-X.Y.Z.zip` | [KOReader client](https://doc.wakapod.app/koreader/) |
| **Wakapod for Light Phone** (beta) | Light Phone III (LightOS 610 or later) | `Wakapod-LightPhone-X.Y.Z.apk` | [Light Phone client](https://doc.wakapod.app/lightphone/) |

All clients share one version number: every [release](https://github.com/jeremieb/wakapod-clients/releases) holds
the files of each client built for that version, with its own section of the release notes.

## Wakapod for Mac

The full Wakapod app for your desktop: feed, queue, saved episodes, folders, and offline downloads. Download
`Wakapod-macOS-X.Y.Z.dmg` from the [latest release](https://github.com/jeremieb/wakapod-clients/releases/latest),
open it, and drag **Wakapod** into **Applications**. The app is signed and notarized by Apple. Sign in with Apple or
Google. Premium is bought on the web with the same account, or carries over from your other apps.

A `.sha256` file next to the `.dmg` lets you check the download with `shasum -a 256`.

[Full Mac guide →](https://doc.wakapod.app/mac/)

The rest of this page covers the clients for handhelds, e-readers, and the Light Phone.

## What you need

- A Wakapod account.
- A device connected to Wi-Fi. The Light Phone also works on mobile data, which counts toward your plan.
- Episodes are streamed, nothing is stored on the device. MP3 episodes only, except on the Light Phone.

## Sign in

Every client signs in the same way, without typing a password on the device:

1. Open Wakapod on the device. It shows a short code (on KOReader, choose **Sign in** first).
2. On your phone or computer, open [wakapod.app/link](https://wakapod.app/link), sign in, and enter the code.
3. After a few seconds the device shows the episode you are listening to (on KOReader, choose **Now playing**;
   on the Light Phone, the menu opens).

If nothing is playing yet, start an episode in Wakapod on another device: it shows up on the device.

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

A podcast player for TrimUI handhelds running [NextUI](https://github.com/LoveRetro/NextUI). Browse your feed and
subscriptions, manage your queue, play any MP3 episode, and keep listening while you play a game.

Download `Wakapod-NextUI-tg5040-X.Y.Z.zip` from the [latest release](https://github.com/jeremieb/wakapod-clients/releases/latest),
unzip it at the root of the SD card (it adds `Tools/tg5040/Wakapod.pak`), then open **Tools > Wakapod**.

| Button | Action |
|---|---|
| **L1** / **R1** | Change tabs: Now Playing, Queue, Feed, Subscriptions |
| **A** | Play, pause, or open |
| **B** | Go back |
| **Left** / **Right** | On Now Playing: back 15 seconds, forward 30 seconds |
| **L2** / **R2** | On Now Playing: previous or next episode. In Feed and Subscriptions: change the filter |
| **X** | More actions. In the queue: move the episode |
| **Y** | Add the episode to the queue, or remove it. On Now Playing: save it to your favorites |
| **START** / **SELECT** | Go to Now Playing / the queue |
| **MENU** | Refresh, About, Sign out, Play in background, Quit |

**Listen while you play a game:** press **MENU** and choose **Play in background**. Open Wakapod again to pause, skip, or
choose another episode.

`Wakapod.pak.zip` in each release is the same pak, for the NextUI Pak Store. The `pak.json` at the root of this
repository describes it for the store.

[Full NextUI guide →](https://doc.wakapod.app/nextui/)

## Wakapod for KOReader

A plugin for [KOReader](https://koreader.rocks). See what you are listening to, browse your queue and favorites,
save episodes, and mark them played. On a compatible Kobo, you can also play episodes on the e-reader itself.

> **Playback is experimental.** It needs Bluetooth headphones or a speaker and a MediaTek Kobo, and has only been
> tested on a Kobo Libra Colour. Clara BW, Clara Colour, and Sage may work. Libra 2 and Io are not supported.
> Connect the headphones first, with the Bluetooth menu of
> [kobo.koplugin](https://ogkevin.github.io/kobo.koplugin/features/bluetooth.html) (a separate plugin).

Download `Wakapod-KOReader-X.Y.Z.zip` from the [latest release](https://github.com/jeremieb/wakapod-clients/releases/latest),
unzip it, copy the `wakapod.koplugin` folder into KOReader's `plugins` folder (on Kobo: `.adds/koreader/plugins/`),
then restart KOReader. Open Wakapod from its icon in the top menu bar, or from **Tools > More tools > Wakapod**.

| Menu or button | Action |
|---|---|
| **Now playing** | Show the current episode |
| **Play** / **Pause** | Play the episode on the e-reader, or pause it |
| **Back 15 s** / **Forward 30 s** | Skip within the episode |
| **Queue** and **Favorites** | Tap an episode to play it, save or remove it, or mark it played |
| **Playback check** / **Playback log** | See what your e-reader supports, and what happened during the last playback |
| **Sign out** | Sign out of Wakapod on this e-reader |

[Full KOReader guide →](https://doc.wakapod.app/koreader/)

## Wakapod for Light Phone

A podcast player for the [Light Phone III](https://www.thelightphone.com). Browse your queue, feed, and library, play
any episode, and keep listening with the screen off.

> **This is an early beta.** It has only been run on an emulator so far, not on a real Light Phone III. It is an
> unofficial tool: not made, reviewed, or approved by Light, and not in Light's Tool Library.

Download `Wakapod-LightPhone-X.Y.Z.apk` and `Wakapod-LightPhone-signing-key.txt` from the
[latest release](https://github.com/jeremieb/wakapod-clients/releases/latest). You also need a computer and a USB cable.

1. Turn on developer mode for your phone in the [Light dashboard](https://dashboard.thelightphone.com).
2. Connect the phone to the computer and, on the phone, open **Settings > Developer > Tool Manager**.
3. In the computer's browser, open the `.local` address shown on the phone, enter the pairing code, then choose
   **Developer**.
4. First time only: upload `Wakapod-LightPhone-signing-key.txt` in **Developer Keys**. Your phone then accepts every app
   signed with this key, so only use the one from this page's releases.
5. Upload `Wakapod-LightPhone-X.Y.Z.apk` in **Upload Tools**. Wakapod appears in the Toolbox shortly after.

| Menu | What it shows |
|---|---|
| **Now Playing** / **Paused** | The current episode: play or pause, skip 15 seconds, change the speed |
| **Up Next** | Your queue |
| **Feed** and **Library** | New episodes, and your podcasts, by folder if you use folders |
| **Saved** and **History** | Your saved episodes, and those you have listened to |
| **Settings** | Your account, playback speed, What's New, and sign-out |

Choose an episode to play it, add it to Up Next, save it, or mark it as played.

[Full Light Phone guide →](https://doc.wakapod.app/lightphone/)

## Updating

Download the new release and install it the same way. On Mac, choose **Replace** when the Finder asks. On the
Light Phone, upload only the new `.apk`. You stay signed in.

## Help

Questions or problems: see the [Wakapod documentation](https://doc.wakapod.app), or open an
[issue](https://github.com/jeremieb/wakapod-clients/issues) in this repository.

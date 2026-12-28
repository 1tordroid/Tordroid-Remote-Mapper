<p align="center">
  <a href="https://tordroid.com/remote-mapper/"><img src="docs/banner.png" width="100%" alt="Tordroid Remote Mapper. Give that button a better job: a remote button opens the app you choose. Android TV and Google TV 7.0 or later, about 69 KB. On the right, its real settings on a TV."></a>
</p>

<p align="center">
  <a href="https://github.com/1tordroid/Tordroid-Remote-Mapper/releases/latest"><img src="https://tordroid.com/b/release-1.0.0--beta.7-7db7f0?style=flat&labelColor=14181f" alt="Release: 1.0.0-beta.7"></a>
  <img src="https://tordroid.com/b/Android%20TV%20%7C%20Google%20TV-7.0%2B-7db7f0?style=flat&labelColor=14181f" alt="Android TV and Google TV 7.0 or later">
  <img src="https://tordroid.com/b/size-69%20KB-7db7f0?style=flat&labelColor=14181f" alt="Size: 69 KB">
  <a href="https://github.com/1tordroid/Tordroid-CleanYourTV/releases"><img src="https://tordroid.com/badge/remote-mapper.svg" alt="Downloads till date"></a>
</p>

<p align="center">
  <a href="https://github.com/1tordroid/Tordroid-Remote-Mapper/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#will-it-work-on-my-tv">Will it work on my TV?</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://tordroid.com/remote-mapper/">Website</a> ·
  <a href="https://t.me/Tordroid_admin">Telegram</a>
</p>

**That button on your remote you never use? Give it a better job.** Many TV remotes have a button that opens one fixed
app. Remote Mapper opens the app you chose instead. On our Xiaomi TV, the Xiaomi TV+ button now opens Live TV in Droid
Stream.

<p align="center">
  <img src="docs/remote-mapper-wide.png" width="820" alt="Make that button useful: Remote Mapper settings on a TV, with the line Xiaomi TV+ opens Droid Stream: Live TV enlarged">
</p>

| The button | Before | Now, on our TV |
|---|---|---|
| **Xiaomi TV+** | One fixed app | Live TV in Droid Stream |

## What it does

- Map a remote button's app to **any installed app**, or to a **section** of an app that offers one. Example: Xiaomi TV+ button opens Droid Stream's Live TV.
- **Empty by default**, a fresh install changes nothing until you add a mapping.
- It looks for a new version about once a day. From beta.5 on, a page then says what is new, once nothing plays, and you press Update now or Tomorrow.
- No key filter, so holding a key (like volume) still repeats.
- It watches only the apps you map, reads nothing on screen, and keeps mappings through updates (with export/import for backup).
- Optional, for your own TV: turn wireless debugging back on after a restart, only on your home Wi-Fi. The switch shows once you allow it from a computer:

  ```
  adb shell pm grant com.tordroid.remotemapper android.permission.WRITE_SECURE_SETTINGS
  ```

  Then turn it on in Remote Mapper, and tick "Always allow on this network" when the TV asks.

## Install

Needs Android TV 7.0 or newer. Download the APK from this repo's [latest release](https://github.com/1tordroid/Tordroid-Remote-Mapper/releases/latest) (the file itself ships with the [Tordroid CleanYourTV release](https://github.com/1tordroid/Tordroid-CleanYourTV/releases), so there's one place to get it), sideload it, and turn on **Remote Mapper** in the TV's Accessibility settings.

**Why that switch?** It lets Remote Mapper notice that a button opened an app you mapped, so it can open yours. You turn it
on once, and it stays on after restarts and updates. It sees only the apps you mapped, reads nothing on the screen and
sends nothing. If the TV says "Restricted setting", which Android 13 and later can do for apps installed from a file,
choose **Allow restricted settings** on the app's page in Settings > Apps, or allow it from a computer:
`adb shell cmd appops set com.tordroid.remotemapper ACCESS_RESTRICTED_SETTINGS allow`.

## Will it work on my TV?

It installs on **any Android TV or Google TV with version 7.0 or later**, whatever the brand. The button decides:

| What your button does | Will it work? |
|---|---|
| **It opens an app** | Yes. Remote Mapper sees that app come to the front and opens yours |
| **It only sends a signal to the TV** and opens no app | No, that button cannot be mapped |

We tested it on a Xiaomi TV X Pro 43 (2025) with Google TV 14. It also runs on a 1 GB Android TV emulator. On another TV, tell us the model and which button you mapped,
in an [issue](https://github.com/1tordroid/Tordroid-Remote-Mapper/issues/new?title=Tested%20on%20%5Bbrand%20and%20model%5D) or on
Telegram.

## Part of the Tordroid family

- **[Tordroid CleanYourTV](https://github.com/1tordroid/Tordroid-CleanYourTV)**, a clean, ad-free Android TV home screen, built on [CleanYourTV](https://github.com/Gathin23/cleanyourtv) by Gathin (65k+ stars), with thanks, and featured in its official [showcase](https://github.com/Gathin23/cleanyourtv/blob/main/SHOWCASE.md#added-features). *Gathin opened the door. We furnished the home.* Remote Mapper is a separate Tordroid app that works beside it, and CleanYourTV's rocket never closes it.
- **[Droid Stream](https://github.com/1tordroid/Droid-Stream-Releases)**, the Tordroid streaming app (Live TV and more).
- More at **[tordroid.com](https://tordroid.com)**.

## Support

Questions and bug reports: [GitHub issues](https://github.com/1tordroid/Tordroid-Remote-Mapper/issues) or Telegram, [t.me/Tordroid_admin](https://t.me/Tordroid_admin). What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Licence

Free to use, **all rights reserved** (see [LICENSE](LICENSE)). This page holds the releases, the changelog and the guide; the
code is not public. Only Tordroid publishes the official app. "Tordroid" is a trademark. Made by Tordroid,
[tordroid.com](https://tordroid.com).

<p align="center"><a href="https://tordroid.com/remote-mapper/"><img src="docs/look/overview.webp" width="100%" alt="Remote Mapper at a glance: a remote button opens the app you want, works with CleanYourTV, try a button before you use it, under 200 KB"></a></p>
<p align="center"><sub>App names and logos in the picture belong to their owners.</sub></p>

<p align="center">
  <a href="https://github.com/1tordroid/Tordroid-Remote-Mapper/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/look/btn-download-dark.webp"><img src="docs/look/btn-download-light.webp" width="165" alt="Download"></picture></a>
  <a href="#install"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/look/btn-setup-dark.webp"><img src="docs/look/btn-setup-light.webp" width="155" alt="Set it up"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/1tordroid/Tordroid-Remote-Mapper/releases/latest"><img src="https://tordroid.com/b/release-1.0.0--beta.12-7db7f0?style=flat&labelColor=14181f" alt="Release: 1.0.0-beta.12"></a>
  <img src="https://tordroid.com/b/Android%20TV%20%7C%20Google%20TV-7.0%2B-7db7f0?style=flat&labelColor=14181f" alt="Android TV and Google TV 7.0 or later">
  <img src="https://tordroid.com/b/size-169%20KB-7db7f0?style=flat&labelColor=14181f" alt="Size: 169 KB">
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

Look at your TV remote. There is a button on it for an app you never open. **Remote Mapper makes that button open the app you do.**

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/look/m-before-dark.webp"><img src="docs/look/m-before-light.webp" width="400" alt="Before: one app, for ever. The button opens the app it came with"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/look/m-after-dark.webp"><img src="docs/look/m-after-light.webp" width="400" alt="Now: the app you chose. The button opens Live TV in Droid Stream"></picture>
</p>

<p align="center"><a href="https://tordroid.com/remote-mapper/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/look/w-button-dark.webp"><img src="docs/look/w-button-light.webp" width="100%" alt="The website of Tordroid Remote Mapper: a remote with one yellow button. That button you never use? Give it a better job. The Xiaomi TV+ button now opens Live TV in Droid Stream."></picture></a></p>

## Install

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/look/m-set-dark.webp"><img align="right" width="400" src="docs/look/m-set-light.webp" alt="One line per button: the real settings screen on a TV"></picture>

1. **Get** the APK from the [latest release](https://github.com/1tordroid/Tordroid-Remote-Mapper/releases/latest). It is about 169 KB.
2. **Install** it on the TV and switch on **Remote Mapper** in the TV's Accessibility settings.
3. **Add a line:** open Remote Mapper, press **Add**, and choose what the button should open.

That is all. Nothing changes until you add a line, and your lines stay through updates.

<br clear="all">

Needs Android TV 7.0 or newer. Download the APK from this repo's [latest release](https://github.com/1tordroid/Tordroid-Remote-Mapper/releases/latest) (the file itself ships with the [Tordroid CleanYourTV release](https://github.com/1tordroid/Tordroid-CleanYourTV/releases), so there's one place to get it), sideload it, and turn on **Remote Mapper** in the TV's Accessibility settings.

**Why that switch?** It lets Remote Mapper notice that a button opened an app you mapped, so it can open yours. You turn it
on once, and it stays on after restarts and updates. It sees only the apps you mapped, reads nothing on the screen and
sends nothing. If the TV says "Restricted setting", which Android 13 and later can do for apps installed from a file,
choose **Allow restricted settings** on the app's page in Settings > Apps, or allow it from a computer:
`adb shell cmd appops set com.tordroid.remotemapper ACCESS_RESTRICTED_SETTINGS allow`.

**"Buttons that open no app"** is a second switch, inside Remote Mapper, and it is off at first. While this is on, Android passes every button press to Remote Mapper, also from a keyboard. It acts only on the buttons you add, lets all others through, and saves or sends none of them.

## What it does

- Map a remote button's app to **any installed app**, or to a **section** of an app that offers one. Example: Xiaomi TV+ button opens Droid Stream's Live TV.
- After each TV start, Remote Mapper looks whether the TV switched its helper off. It puts it back only if it was on before and you gave it the permission to do so.
- **Empty by default**, a fresh install changes nothing until you add a mapping.
- It looks for a new version about once a day. From beta.5 on, a page then says what is new, once nothing plays, and you press Update now or Skip. After Skip it asks again after three days.
- **Add a button** on the TV: name the app the button opens, then choose what should open instead: an app, a section, a TV settings page (Network, Picture, Sound) or an HDMI input.
- **Test a button**: press it and the page says what it would open, without opening anything.
- **Buttons that open no app** (colour buttons, for example), optional and off until you turn it on. While this is on, Android passes every button press to Remote Mapper, also from a keyboard. It acts only on the buttons you add, lets all others through, and saves or sends none of them. Home, Back, OK, the arrows, power and volume can never be added. Experimental: a button you added does one thing per press and does not repeat while held. The first volume press moves one step, then holding slides for 4 seconds. During those 4 seconds a button you added does its original job. On a busy TV a button may still open its own app first.
- It watches only the apps you map, reads nothing on screen, and keeps mappings through updates (with export/import for backup).
- Optional, for your own TV: turn wireless debugging back on after a restart, only on your home Wi-Fi. The switch shows once you allow it from a computer:

  ```
  adb shell pm grant com.tordroid.remotemapper android.permission.WRITE_SECURE_SETTINGS
  ```

  Then turn it on in Remote Mapper, and tick "Always allow on this network" when the TV asks.

## Will it work on my TV?

It installs on **any Android TV or Google TV with version 7.0 or later**, whatever the brand. The button decides:

| What your button does | Will it work? |
|---|---|
| **It opens an app** | Yes. Remote Mapper sees that app come to the front and opens yours |
| **It only sends a signal to the TV** and opens no app | Maybe. Turn on "Buttons that open no app" and add it. Experimental. Which buttons can be added depends on the TV. For a button that opens an app, use "Add: a button that opens an app" instead; its own app can show for a moment first. |

We tested it on a Xiaomi TV X Pro 43 (2025) with Google TV 14. It also runs on a 1 GB Android TV emulator. On another TV, tell us the model and which button you mapped,
in an [issue](https://github.com/1tordroid/Tordroid-Remote-Mapper/issues/new?title=Tested%20on%20%5Bbrand%20and%20model%5D) or on
Telegram.

## Part of the Tordroid family

- **[Tordroid CleanYourTV](https://github.com/1tordroid/Tordroid-CleanYourTV)**, a clean Android TV home screen, built on [CleanYourTV](https://github.com/Gathin23/cleanyourtv) by Gathin (65k+ stars), with thanks, and featured in its official [showcase](https://github.com/Gathin23/cleanyourtv/blob/main/SHOWCASE.md#added-features). *Gathin opened the door. We furnished the home.* Remote Mapper is a separate Tordroid app that works beside it, and CleanYourTV's rocket never closes it.
- **[Droid Stream](https://github.com/1tordroid/Droid-Stream-Releases)**, the Tordroid streaming app (Live TV and more).
- More at **[tordroid.com](https://tordroid.com)**.

## Support

Questions and bug reports: [GitHub issues](https://github.com/1tordroid/Tordroid-Remote-Mapper/issues) or Telegram, [t.me/Tordroid_admin](https://t.me/Tordroid_admin). What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Licence

Free to use, **all rights reserved** (see [LICENSE](LICENSE)). This page holds the releases, the changelog and the guide; the
code is not public. Only Tordroid publishes the official app. "Tordroid" is a trademark. Made by Tordroid,
[tordroid.com](https://tordroid.com).

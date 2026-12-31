# Remote Mapper changelog

Newest first. Remote Mapper comes with the releases of
[Tordroid CleanYourTV](https://github.com/1tordroid/Tordroid-CleanYourTV/releases); each update installs over the one before
and keeps your buttons.

## 1.0.0-beta.12 (31 December 2026)

**Better**
- The button you are on is now light with dark words, so you can see it from the sofa.
- A button that opens an app switches to your choice a little sooner.
- On Xiaomi TVs, the TV+ button is shown by its name when you add it.
- With "Buttons that open no app" on, holding the volume button moved one step only. Now the first press moves one step
  and holding slides after that.
- After a TV update or a restart, Remote Mapper looks whether the TV switched its helper off and puts it back, where you
  gave it the permission to do so.
- An About part at the end of the page, with links to Tordroid on GitHub and to tordroid.com.

## 1.0.0-beta.11 (31 December 2026)

**New**
- Add a button on the TV itself: name the app the button opens, then choose what should open instead.
- More to open: a TV settings page (Network, Picture, Sound) or an HDMI input, next to apps and sections.
- Test a button: press it and the page says what it would open, without opening anything.
- Buttons that open no app, such as the colour buttons, can get a job too. This is optional and off until you turn it
  on. While it is on, Android passes every button press to Remote Mapper, also from a keyboard: it acts only on the
  buttons you add, lets all others through, and saves or sends none of them. Home, Back, OK, the arrows, power and volume
  can never be added. Experimental: a button you added does one thing per press and does not repeat while held.

## 1.0.0-beta.10 (31 December 2026)

**Better**
- The update page says more clearly what to do when your TV asks the first time, and its buttons grow with large text.
- After failed update checks, Remote Mapper waits longer each time before it asks again.
- Security and stability improvements.

## 1.0.0-beta.9 (30 December 2026)

**Changed**
- When a new version is ready, you choose Update now or Skip. After Skip, the same version is offered again after three
  days. Until then a button in Remote Mapper updates it whenever you like.

**Better**
- An update that could not be installed is put aside with a short message and tried again later.
- Security and stability improvements.

## 1.0.0-beta.8 (28 December 2026)

**Better**
- Security and stability improvements.

## 1.0.0-beta.7 (28 December 2026)

**Better**
- Ready for the newest Android devices, which handle memory in larger pages.

## 1.0.0-beta.6 (27 December 2026)

**Better**
- Security and stability improvements.

## 1.0.0-beta.5 (26 December 2026)

**New**
- A page that tells you about an update and what is new in it, with Update now and Tomorrow. It waits until nothing plays.
  You see it from the update after this one.

**Better**
- Mapping files you import are checked more carefully: one that is far too large or damaged is refused.
- Security and stability improvements.

## 1.0.0-beta.4 (22 December 2026)

**Fixed**
- Wireless debugging comes back after the TV restarts, when you switched that on. The first time, tick "Always allow on
  this network" when the TV asks.
- Updates are found on a TV that only sleeps, and a check that fails is tried again after half an hour.
- The settings show the mapper as on when it was switched on over ADB.
- Export and Import no longer crash on Android TV 7.

## 1.0.0-beta.3 (20 December 2026)

**Better**
- The settings show the names of your apps instead of package names.
- Smoother updates.

The first version with a release page of its own.

## 1.0.0-beta.2 (20 December 2026)

**Better**
- When Android wants you to confirm an update, its question now comes up on the TV and one press is enough.
- The mapper stays switched on after it has updated itself.

## 1.0.0-beta.1 (20 December 2026)

The first version.

- A button on the remote that opens one fixed app can open the app you choose, or a section of an app that offers one.
  Example: the Xiaomi TV+ button opens Live TV in Droid Stream.
- Empty at first: nothing changes until you add a mapping. It filters no keys, so holding a volume button keeps working.
- Export your mappings to a file and import them again.
- For your own TV: wireless debugging can come back after a restart, only on your home Wi-Fi.
- It finds its own updates.

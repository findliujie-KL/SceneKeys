# Changelog

Dates are the release dates. Versions follow `major.minor.patch`; while
SceneKeys is at 0.x, anything may still change.

## 0.9.18 — 2026-12-31

Works until 31 May 2027, like 0.9.17. Settings from earlier versions are read as
they are.

**Settings**
- Right-click an app's tile for its menu: hide it, remove it, or go back to its
  known F-keys. It's the same menu as the **⋯** by the app's name.
- Any app can be hidden now, including one you've set up. Hiding only takes the
  tile away; the app's F-keys stay as you chose them.
- Tiles keep their icons while the apps are closed. For that, `settings.ini` now
  notes where the apps you've set up or hidden are on your PC. It stays on your
  PC, like everything else in that file.

## 0.9.17 — 2026-11-29

Works until 31 May 2027. 0.9.5 and every build before it stop changing keys on
30 November 2026: download this one to carry on. Settings from earlier versions
are read as they are. (0.9.6 to 0.9.16 were never published; their changes are
here.)

**Setting up a keyboard**
- The check asks for `F4`, `F5` and `F6` in order instead of `F5` three times,
  and draws the F-row: each key turns green as it arrives as an F-key. Examples
  of what F-keys do in apps take turns beside it.
- When a key arrives as a shortcut, the message says which one (volume, the
  Menu key, browser Back, the Windows key…), and **How?** opens a page on
  turning on Fn Lock: Fn + Esc, Fn on its own, Fn + left Shift, the PC's setup
  screen, and a button that switches a Logitech keyboard with no Fn Lock key.
- Setting a keyboard up again starts with the same check.

**Settings, redesigned**
- A tab for each keyboard, over its keys drawn as keycaps: click a key to
  change it. The grid of drop-downs below is gone.
- Apps are tiles with their icons: every app set up and every app running now,
  then the desktop, Other apps and Add an app. Pick one to see its keys, with
  three choices under each, named for what they do (*Vol −*, *Save As*,
  *Own…*).
- Fewer words: a one-line title with a link to the guide; the language and the
  Logitech option are at the bottom.

**Apps**
- The first time an F-key does its shortcut in an app SceneKeys knows nothing
  about, a small tile in the corner offers to let that app keep the key. Once
  per app and key.
- Apps whose only window belongs to a hidden one (some WPF apps) are now seen
  as running, so Settings lists them.

**After sleep**
- A few seconds after the PC wakes from sleep or hibernation, or you sign back
  in, SceneKeys starts its key handling, media detection and keyboard detection
  afresh. Just after waking, Windows can quietly drop a keyboard hook, which
  left the F-keys plain until SceneKeys was restarted.
- If no key has reached SceneKeys for ten minutes while the PC is in use, its
  keyboard hook is renewed. A shortcut stuck for 15 seconds (brightness, say)
  no longer holds up the ones behind it.
- New in the tray menu: **Restart SceneKeys**, to do the same by hand.
  Diagnostics shows when it last started afresh, and why.

## 0.9.5 — 2026-09-25

Stops changing keys on 30 November 2026, like 0.9.0 and 0.9.2. Settings from
earlier versions are read as they are. (0.9.3 and 0.9.4 were never published;
their changes are here.)

**Keyboard presets**
- Presets for 33 keyboards: Dell, Lenovo, HP, ASUS, Huawei, Honor, Samsung and
  Microsoft laptops, and Logitech, Microsoft, Apple and Keychron keyboards. Each
  comes from the maker's numbered manual or picture, or from a real keyboard;
  the four that couldn't be checked that way say so.
- The preset picker lists presets by maker and draws the chosen preset's keys,
  with its note, so you can compare them with your keyboard.
- A keyboard set up from a preset that has since been renamed keeps finding it.
  A few earlier presets that couldn't be checked are gone; keyboards set up from
  them keep their keys.

**Shortcuts**
- New: **App switch** (Alt+Tab) and **Open media player**, printed on several of
  these keyboards.

**Apps**
- SceneKeys now knows the F-keys of Everything, Double Commander, FreeCommander,
  Directory Opus, XYplorer, Files and One Commander, from each app's own
  documentation.

## 0.9.2 — 2026-09-22

Still stops changing keys on 30 November 2026, like 0.9.0. Settings from 0.9.0
are read as they are. (0.9.1 was never published; its changes are here.)

**Setting up a keyboard**
- Setup says which keyboard it is setting up, and has two steps: press `F5`
  three times in a row to confirm the keyboard sends F-keys first, then say
  what's printed on each key.
- Presets are used only when you choose one. SceneKeys no longer picks one from
  the keyboard's name, so a Huawei laptop isn't taken for a MateBook X.
- A keyboard with no name of its own is called "Bluetooth keyboard" or "USB
  keyboard", never after a guessed maker.
- Keys the keyboard does itself can be marked as printed on the key: keyboard
  backlight, Wi-Fi, Easy-Switch, the maker's app, or something you name. They
  stay F-keys, and SceneKeys says to hold Fn for what's printed.

**The first-use guide**
- Can't be finished without a keyboard, and opens again at each start until
  one is set up. Settings leads back to it until then.
- Has its own English / 简体中文 switch, and moves on by itself once a keyboard
  is added.
- Its examples follow the keyboard you set up.

**Apps**
- Apps SceneKeys knows (about 50) keep their F-keys with nothing to set up,
  including ones already open when SceneKeys starts.
- A new settings file sets up only File Explorer and the desktop. Running apps
  SceneKeys doesn't know are no longer listed; they can still be added.
- New shortcut: **open an app**, from the Start menu's apps or any program.
- While media plays, volume, brightness and playback shortcuts now win over a
  shortcut you gave that app alone too.

**Fixes**
- The desktop no longer claims `F3` is Search.

## 0.9.0 — 2026-09-20

The first public build.

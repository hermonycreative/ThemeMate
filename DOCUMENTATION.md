# ThemeMate Documentation

**A Theme Suite for Blender — everything theme-related, in one place.**

Updated for **ThemeMate 1.3.0**.

[Changelog](CHANGELOG.md) · [ThemeMate](README.md)

What each part is for, and what is worth knowing. The buttons and tooltips
explain the rest, and finding things out yourself is half the fun.

## Contents

1. [Getting Started](#1-getting-started)
2. [User Manual](#2-user-manual)
3. [Guides & Workflows](#3-guides--workflows)
4. [Technical Reference](#4-technical-reference)
5. [Help & Support](#5-help--support)

## 1. Getting Started

### 1.1 Installation & Compatibility

1. Download the ThemeMate add-on ZIP file. Do not unpack it.
2. In Blender go to Edit > Preferences > Add-ons > Install. In Blender 4.2 and
   newer it sits in the small arrow menu at the top right as "Install from
   Disk". From 4.2 on you can also simply drag and drop the ZIP into Blender.
3. Enable ThemeMate.
4. Press N in the 3D Viewport and open the ThemeMate tab.

ThemeMate runs on Blender 3.3 and newer, and only shows what your Blender
version supports.

### 1.2 Interface Overview

| Section | Purpose |
| --- | --- |
| Switcher & Manager | Apply, install, rename, delete themes |
| Scheduler | Themes by time of day |
| Editor | Build, edit and publish themes |
| Palettes (Companion) | A color library, for themes or anything else |
| Converter | Make a theme fit another Blender version |
| Backup & Restore | All your themes in one ZIP |
| Labs | Experiments |

The triangle in the panel header opens or closes all foldables, the gear opens
the preferences. Order and location are up to you (Preferences > General > Panel
Order & Location).

## 2. User Manual

### 2.1 Switcher & Manager

- Browse & Manage Themes: click to apply, star for favorites, pencil to rename,
  X to delete. A lock means protected, click it to see why.
- Select Multiple (Browse & Manage and Popup Browser): tick several themes to
  add to or remove from favorites, or delete them at once. All, None, Invert
  and Favorites (ticks exactly your favorites) help with the ticking.
- Install: .xml or .zip, also Blender Extension packages. Every new theme starts
  as a live preview: "Install Only" or "Install & Apply". If the name exists:
  "Keep Both" or "Replace" (keeps star and Scheduler slots).
- Checked before applied: small defects are repaired in a temporary copy, broken
  files are refused. Your current theme stays.
- Other Blender version: compare Preview and Preview Converted, Install takes
  the one shown.
- Popup Browser: the browser on a shortcut. Assign one in Preferences > Keymaps,
  all shortcuts are empty by default.
- Theme Fade: blends into the new theme instead of jumping.

### 2.2 Scheduler

- Up to 8 slots, each with a theme and a start time. A new Scheduler comes with
  four ready-made slots (morning, day, evening, night).
- Switching by hand while it runs: pause until the next slot, pause for some
  minutes, or stop it.
- It pauses by itself during a Project Preview or a Remixer preview (Labs, WIP),
  and carries on afterwards.
- "Restore Previous Theme on Disable" (on by default) brings back what you had.
- Header icon: "Show Toggle in Header" puts a small Scheduler icon into the 3D
  Viewport header (left, center or right) or the Tool header. Click it to switch
  the Scheduler on or off without opening the panel. It also shows the state:
  running, paused, off, or locked during an Editing Session.

### 2.3 Theme Editor

Start Editing on a base theme > change colors live > Save Checkpoint now and
then > save as Project, export or publish > Quit Session, and Blender returns
exactly to your earlier theme.

During an Editing Session the other foldables are locked on purpose, so nothing
can switch the theme away while you edit it. Palettes stay usable.

Session:
- Undo / Redo, Revert to Checkpoint, Reset to Base Theme.
- Save Session as Copy before a risky experiment.
- Header buttons for the common actions, chosen in Editor Options > Session
  Header.
- After a crash: Resume, Keep as Project or Discard.

Modes (switch any time, they share one theme):
| Mode | Purpose |
| --- | --- |
| Basic | The essentials in one list |
| Advanced | Big areas combined, with presets |
| Full | Every property, editor by editor |

Tools:
- Important and Done (Full): your progress tracker. The pin marks a category as
  Important and moves it to the top, the checkbox marks it Done and moves it to
  a Done list at the bottom, so you always see what is left. The marks are saved
  with every checkpoint.
- Visual Guide (Full): the eye lights up what a category colors. Hints explain
  the tricky ones.
- Quick Tweaks: transparency, tint, brightness, desaturate. In every mode.
- Presets: shipped and your own. Manage Presets groups and renames yours.
- Save / Export Theme: into Blender's theme library or any folder, optionally
  converted to another Blender version.

Publishing:
Publish Theme sits in a running session and next to every saved project. It
builds a Blender Extension ZIP (Blender 4.2 and newer), ready for
extensions.blender.org or for sharing.
- Nice to know: the ID is forever once the theme is approved on
  extensions.blender.org. Check it before publishing.
- No "theme" in the ID: the site names the download theme-<ID>-v<version>.zip,
  so my_look_theme turns into theme-my-look-theme-...
- New upload, new version number.
- Tagline: max 64 characters, no punctuation at the end.
- During a session the last checkpoint is published. Save one first.

### 2.4 Palette Companion

A color library. Drag a swatch onto any color field, or copy and paste.

- Where: sidebar, Properties editor, or both. In the Properties editor pick any
  tabs (Tool, Render, Output, View Layer, Scene, World, Material) or All.
- Not just for themes: use it for materials, scenes, anything.
- Import: palette files, from an image, from an installed theme, or a palette
  library.
- Lock a palette to protect its colors.

### 2.5 Converter

An old theme installs, but every color it does not know falls back to Blender's
default. The Converter rebuilds it as a complete file for one Blender version.

ThemeMate itself needs Blender 3.3 or newer, but the themes it converts can be
from any version between Blender 2.80 and 5.4, in both directions: an old 2.8x
theme up to 5.x, or a 5.x theme down for an older Blender.

- Convert Now: one theme.
- Theme Library Upgrader: your whole library at once. "Create as New File" keeps
  the originals, "Replace Originals" overwrites them (keeps star and slots).

### 2.6 Backup & Restore

Scan > Backup puts your installed themes into one ZIP, Select ZIP > Restore
brings them back. Themes only: your ThemeMate settings have their own backup
under Preferences > Data.

Only for extension themes from extensions.blender.org: if the site no longer
lists a theme you restored (for example because its author took it down),
Blender's Extensions view marks it as "Orphan". It still works. If such a
package was built for an older Blender and offers an update that fails, leave
that update button alone.

### 2.7 Labs

- Remixer: blends two themes into a new one.
- Invert Current Theme: the theme on screen, inverted. Restore Original brings
  yours back.
- Theme Comparison: compares two themes, mainly for testing.

Surface Only limits Remixer and Invert to the big surfaces.

### 2.8 Preferences at a Glance

| Preferences | Settings |
| --- | --- |
| General | Panel order and location, startup state, Theme Sync, notices |
| Switcher / Manager | Fade, favorites, popups, version mismatch |
| Scheduler | Restore, fade, header icon |
| Editor Options | Session folder, undo, checkpoint reminder, crash recovery, header buttons |
| Keymaps | All shortcuts, empty by default |
| Data | Settings Backup, Reset to New Install, Data Cleanup |

## 3. Guides & Workflows

### 3.1 Creating Your First Theme

1. Pick a base close to what you want.
2. Basic: backgrounds, accent, roundness.
3. Quick Tweaks for the mood.
4. Save Checkpoint whenever you like what you see.
5. Advanced / Full for details, the Visual Guide shows what is what.
6. Save Session as Project, then Save / Export Theme.

### 3.2 Combining Editor Modes

Basic for the rough pass, Advanced for single areas, Full for the last details.
Careful: a combined picker in Basic or Advanced sets every color behind it
again, also those you fine-tuned in Full (unless you left them out with the
In/Out toggles).

### 3.3 Publishing a Theme Extension

1. Save a checkpoint and the project.
2. Publish Theme, check the ID first.
3. Set Min. Blender to the oldest version you want; ThemeMate converts for it.
   Optionally tick Set a Max. Blender and pick the newest Blender that may install
   the theme (5.2 means every 5.2.x). Left unticked, no limit is written.
4. Build the ZIP and test it in a clean Blender.
5. Upload to extensions.blender.org.

Until approval the site only offers the ZIP. Variants need their own ID, two
extensions with the same ID replace each other.

### 3.4 Converting Legacy Themes

- One theme: just install it, the Version Mismatch dialog takes over.
- Whole library: Theme Library Upgrader.
- For an older Blender: export with the Blender Version option.

Themes from before Blender 2.80 cannot be converted.

### 3.5 Changing Colors Outside ThemeMate

ThemeMate re-applies your Switcher theme at every start and file change, so
colors changed only in Blender's own preferences get lost. Keep them by saving
them as a theme and applying it in the Switcher, or turn off "Keep Theme Across
Files". During a session: changed something outside, save a checkpoint.

### 3.6 Moving to a New Blender Version or Computer

1. Old: Backup & Restore > Backup, and Preferences > Data > Settings Backup.
2. New: install ThemeMate, restore both.
3. Run the Theme Library Upgrader.
4. Take your session folder along for your projects.

## 4. Technical Reference

### 4.1 Version Compatibility

- ThemeMate runs on Blender 3.3 and newer. Features a version cannot do are
  hidden.
- Themes are always written for one Blender version. The Converter knows every
  version from 2.80 to 5.4 and converts in both directions. "Alpha" or "Beta"
  marks a Blender that is not final yet (currently 5.4).

### 4.2 Conversion Logic

A converted theme is a complete file for its target version: everything that
version knows is in it, nothing else. To get there the Converter walks a version
ladder step by step (4.4 > 4.5 > 5.0 > ...): new properties get a matching old
color or the default, removed ones are dropped, merged ones are carried over.
Many of these mappings were picked by hand.

### 4.3 Data Storage & File Handling

Everything lives in a ThemeMate folder inside Blender's config folder for your
version. On Windows:

```text
%APPDATA%\Blender Foundation\Blender\<version>\config\ThemeMate\
```

| Data | Location |
| --- | --- |
| Settings | user_prefs.json |
| Favorites, Scheduler | browser_state.json |
| Sessions and projects | Editing_Sessions (or your own folder) |
| Presets, palettes | User_Presets |
| Themes | Blender's own theme folders |

Uninstalling ThemeMate leaves your themes and data in place.

### 4.4 Safety & Recovery Mechanisms

- Always a way back: previews, installs, Remixer and Invert remember your theme,
  even through a crash.
- Sessions survive crashes.
- Locks while you edit.
- Safe writes: never half a file. Damaged files are kept as .broken copies,
  readable parts are rescued.
- Two Blenders at once do not overwrite each other's data.
- ZIPs are checked before anything is written.
- No user paths in your .blend files.
- Projects from a newer ThemeMate are refused instead of damaged.

## 5. Help & Support

### 5.1 Troubleshooting

| Problem | What to check |
| --- | --- |
| No ThemeMate tab | N in the 3D Viewport, scroll the tabs; check the add-on is enabled |
| Foldable is locked | A session or Project Preview is running |
| Theme will not apply | It was refused with a reason; try Preview Converted |
| Theme looks off | Grey panels and the like: made for another Blender version, convert it |
| Colors gone after restart | See 3.5 Changing Colors Outside ThemeMate |
| Scheduler does not switch | Enabled? Slot ticked? Paused? Try Refresh Now |
| Session gone after crash | Open the Editor: Resume |
| Changes lost after quitting | Save as project or export before quitting |

Console: on Windows Window > Toggle System Console, on Linux and macOS start
Blender from a terminal. Look for [ThemeMate].

### 5.2 Contact & Feedback

Feedback of any kind is very welcome, ThemeMate grows from it.

| Contact | Link |
| --- | --- |
| Discord | https://discord.gg/FXHPfNn2Bf |
| Superhive Market | https://superhivemarket.com/creators/hermonycreative |
| Gumroad | https://gumroad.com/hermonycreative |
| GitHub | https://github.com/hermonycreative |

For a bug report: Blender version, operating system, what you did, what
happened, any console error.

---
ThemeMate - HERMONY / L4vill3

[Changelog](CHANGELOG.md) · [ThemeMate](README.md)


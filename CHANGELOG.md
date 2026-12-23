# ThemeMate Changelog

<!--
Copyright (C) 2025-2026 Sebastian L. (HERMONY / L4vill3)
SPDX-License-Identifier: GPL-3.0-or-later
-->

[Documentation](DOCUMENTATION.md) · [ThemeMate](README.md)

Latest entries: [v1.3.0](#v130) · [v1.2.2](#v122) · [v1.2.1](#v121)

All notable changes to this project are documented in this file.
*Based on available personal notes.*

**About this changelog:** a line like "changed something in the preferences" tells you next to nothing - so each entry here says what
changed, where to find it and, now and then, why.
The 0.x entries below are development-era numbers, handed out as the work went along rather than by any strict scheme - a few jumps and odd
groupings in there are simply how the notes happened to line up. From v1.0.0 on ThemeMate sticks to standard versioning (MAJOR.MINOR.PATCH):
fixes bump the last number, new features the middle one, and the first one only moves for a bigger break (a changed project/session format, say).

**Why ThemeMate is so strict about Blender versions:** every theme XML it writes is meant to be a complete file for exactly one Blender
version - each attribute the conversion tables know for that version is in there, and nothing it doesn't know is left behind. Not a stub
that leans on Blender to fill the gaps with whatever its defaults happen to be. That's why conversions walk a fixed version ladder with
per-version structure data, fill what a version added with that version's own defaults, and drop what it lacks.
A complete file is a more exact picture of the theme than a patchy skeleton laid over Blender's default theme - the gaps in such a skeleton
quietly turn into default colors, and that's where the deviations usually come from.
Example: a 4.5 theme installs fine in 5.x, but its panel background just stays default grey, because the file knows nothing about the
merged 5.x panel colors. The converter fills them from the old per-editor panel colors instead. Many of these special-case corrections
were chosen by hand, color by color, rather than coming out of one general rule.

---

## v1.3.0

### Added
- **Publisher, Max. Blender:** A new optional setting below Min. Blender. Tick "Set a Max. Blender" and pick the newest Blender that may install 
  the theme (e.g. 5.2 means every 5.2.x). Left unticked, nothing changes. Blender refuses themes that do not fit the running version, ThemeMate's installer
  does not: the theme still installs through ThemeMate on any Blender.

### Fixed
- **Browser, Extension install:** A theme whose Blender limit ends right at your Blender (a maximum of 5.3.0 on Blender 5.3.0, for example) was not
  unlocked and the install did nothing. It installs now.
- **Quick Tweaks, Brightness, Tint and Desaturate:** A few backgrounds did not move with the sliders: the Panel Outline (Blender 5.x), the Asset
  Shelf and the channel list backgrounds, and in Blender 4.x the sub panel colors of the 3D Viewport, Image Editor, Top Bar and Status Bar.
  They follow now.
- **Quick Tweaks, Protect Text Legibility and Desaturate (before Blender 5.3):** The text in the editor headers is nudged and muted together with the
  other texts. Before, it kept its color while everything around it changed.

## v1.2.2

### Added
- **Browser, Select Multiple:** Favorites show their star in the list. A new Favorites button next to All, None and Invert ticks exactly them.

### Fixed
- **Editor, Texts (Basic and Advanced, before Blender 5.3):** The text in the editor headers, like the "ThemeMate:" label, follows the Texts color
  now. Before, it kept its old color and stood out. In Advanced it comes with the Editors switch, the Status Bar keeps its own.
- **Editor, 3D Viewport Background:** Advanced no longer shows the old type, or hides Gradient Low, after the type was changed in Basic or in
  Blender's Preferences.
- **Advanced Editor, Row Tint:** After switching from Basic or the Full Editor the color field shows the theme's current row tint.
- **Editor, Done All on the Preferences page (before Blender 5.1):** The Done list no longer gets an empty "Preferences" entry.
- **Save as Project, overwriting:** If something goes wrong while the new project is written, the old one is put back. In a rare case it could stay
  under a set-aside name and no longer be listed.

### Changed
- **Editor, 3D Viewport Background:** The type is a dropdown in Basic, Advanced and the Full Editor, instead of a button that opened a popup.
- **Full Editor, 3D Viewport:** Navigation Gizmo Text is now called Text & Nav Gizmo, because the color is the viewport's text as well.
- **Theme lists:** The Base Theme picker, the Converter library, the Remixer sources and Extract from Installed Theme show the same themes as the
  Switcher. A theme installed outside ThemeMate shows up after Reload Themes.
- **Tidied up:** The preset windows, the Editor pages and the shared popups are built from common pieces now, which took a lot of code out. Nothing
  should look or work differently, except the tooltips: the Group field of a new preset explains itself in all five preset categories, and "UV geom
  presets" is now "UV Elements presets".

## v1.2.1

### Fixed
- **Theme lists, sort A-Z:** The sort button in the Switcher's lists now puts the themes in alphabetical order. Before, longer lists came out shuffled.
- **Theme names:** The Remixer sources, the Converter library, the Upgrader list and the Base Theme picker show a theme the way the Switcher does
  (underscores as spaces, capitals for an all-lowercase name). Before, each list had its own spelling of the same file.
- **Scheduler, Add Slot:** Blender no longer freezes when a slot's start time is one that another slot already has. New slots also pick a free time.
- **Scheduler, start time fields:** What you type into a slot's hour or minute field is read as two digits and shown that way. "0325" in the hour
  field used to stay on screen while the slot started at 03. The hour field says in its tooltip that it is a 24-hour clock.
- **Palettes, Generate from Image and from Theme:** Flat pictures with one dominant color no longer produce colors that are not in the image, and
  16-bit or float pictures with soft or transparent edges no longer add darker copies of their colors.
- **Text Style:** Resetting a single field moves the master sliders along with it. After Continue, Revert to Checkpoint or Reset to Base Theme the
  sliders show the loaded values instead of the defaults.
- **Basic and Advanced Editor, Widget Inners:** The swatch starts from, and resets to, a color its widgets really have. It used to show the
  Buttons color or the Box color.
- **Text windows (Changelog, Differ and others):** A text of your own that carries the same name is no longer overwritten. ThemeMate shows its own
  next to it.
- **Switching ThemeMate off while saving:** The theme list and the path fields come back as they were instead of staying emptied.
- **Background presets:** Restore to Snapshot also switches the Advanced Editor's background type, as Apply already did.
- **Labs, Remixer:** Refresh Themes clears a Theme A or B pick whose file is gone. Before, it stayed selected.
- **Texts and tooltips:** The Dope Sheet page is headed like the editor picker, Dope Sheet / Timeline. The "Tested with Blender" range in the
  Preferences includes 5.4 (Alpha). The session buttons (Restore Backup & Continue, Continue Anyway, Convert & Continue) say what they really do.

### Changed
- **Smoother on network drives:** Panels, headers and popups no longer read files from disk on every redraw. With the session folder on a network
  share, Full Editor Color Sets, Undo and Redo, Saved Projects, Browse & Manage, the preset popups, the export dialogs and the Scheduler theme picker
  used to wait for the share on every mouse move.
- **Less needless work:** Several actions did their job twice or once per item, now once. Swap A/B in the Remixer mixes one time, not two, and
  Batch favorites, Pin All, Done All and Expand All write their file once for the whole page. Generate from Image needs half the memory.
- **Scheduler, Blender 3.3 to 5.3:** A theme is applied in the window's context in one step. If Blender refuses that context, nothing is applied
  half-way anymore.
- **Tidied up:** Unused code is gone from the add-on, and its comments and the test descriptions say what the code does now, not how it came to be.

---

## v1.2.0

### Added
- **Presets, rename:** Your own presets and groups can be renamed now. The button that opened "Move Presets between Groups" is called
  **Manage Presets**, each of your presets and groups there has a pencil next to it. Built-in presets keep their names.
- **Palettes (Companion) in the Properties editor:** Choose which tabs it shows in, freely combined: Tool, Render, Output, View Layer, Scene, World and
  Material, with an **All** button. Preferences, General, Panel Order & Location, under Palettes. Scene alone stays the default.
  The Companion is already in ThemeMate, so there's no reason to keep it to theme work. If your palettes help you with materials, scenes or anything
  else, put them wherever you need them.

### Changed
- **Basic and Advanced Editor (Blender 5.0 and newer):** The outline of the header menus (File, Edit, View and so on) only shows on hover, so it now
  follows **Outlines Selected** instead of Outlines. The Full Editor hint for these menus explains it.
- **Full Editor, header menu hint (Blender 3.3 to 4.5):** It now says what Outline does there too: nothing before 4.0. In 4.0 to 4.3 only its
  alpha counts, it sets how strong the border on hover shows. From 4.4 Outline is the border you see on hover.
- **Visual Guide and Presets:** The single-button previews (Pie Menu, Menu, Tooltip) and the "... - Presets" buttons in Basic, Advanced and
  Full have one height now, a little taller than before, like the Progress Bar Preview.
- **Labs, Invert:** The button is called **Invert Current Theme** now, it only ever inverts the theme on screen. It sits right under Surface Only.
- **Theme names:** A theme shows under the same name everywhere in ThemeMate, and the same as in Blender's own theme list. A file name in all small
  letters gets capitals (my_theme becomes My Theme), a name with capitals of its own stays as its author wrote it. The Switcher used to keep the
  small letters while the Scheduler did not.

### Fixed
- **Labs, Invert and Remixer (Surface Only):** Both now treat the same colors as background. Invert no longer leaves channel rows, metadata, scope and
  preview backgrounds, the node backdrop and the text editor's line numbers dark. The Remixer blends them instead of letting them jump at 50 %, and on
  Blender 4.5 and older also the channel and list region, the scrubbing bar and the asset shelf.
- **Labs, Remixer:** Opening a second Blender no longer takes the mix of a Remixer preview running in the first. Save Theme and Send to Editor there
  used to say "No preview available" with the remix still on screen.

---

## v1.1.1 - Bug Fixes

### Changed
- **Settings Backup** has six boxes now: Settings, Keymaps, Scheduler, Favorites, Palettes and Editor Presets. Each restores only its own content.
  Scheduler and Favorites replace what is there, and a restored Scheduler starts without a pause. Settings Backups made with an older version cannot be
  restored any more.
- **Data Cleanup** has Favorites, Scheduler and Remembered State as boxes of their own, instead of one for all of them.

### Fixed
- **Start-up:** Starting Blender by opening a .blend (double click) no longer skips ThemeMate's start-up. The palette library, saved settings and more
  were not read then. Colors changed after such a start were gone at the next one, and a palette button could overwrite a newer library file.
- **Your theme:**
  - A theme file Blender cannot load leaves your theme as it was, also at the end of a Theme Fade. Opening another file during a fade finishes it
    instead of leaving a mix of colors.
  - "Install Only" and Cancel in the install preview keep colors you changed by hand. Cancel no longer deletes a file inside an extension theme.
  - If your old theme cannot be put back, its copy is no longer deleted. The Switcher keeps it as "Recovered Theme".
  - A theme you picked in Blender's own menu is no longer replaced by the one from before a preview at the next start.
  - A second Blender window no longer uses up or deletes the way back of a preview in the first one. Remixer and Project Preview keep theirs when you
    open another file, and when you start them during a fade.
  - Disabling the add-on with a Remix on top of an Invert no longer leaves the inverted colors on screen.
  - Themes that needed a repair can be applied again on Blender 3.3 to 4.1.
  - Renaming the theme you use keeps it marked as the current one (Blender 4.2 and newer).
  - A restore or install that is cut off halfway no longer leaves a theme, preset or settings file behind only as a hidden copy.
  - Installing a theme that shows under the same name as another one applies the new file, not the other one.
- **Sessions:**
  - Quit with a Visual Guide on no longer puts the session's colors into your own theme later.
  - With Auto-Save Preferences off, Quit and crash recovery no longer save your other unsaved preferences along.
  - Quit no longer takes a session for unchanged, and deletes it without asking, when only an earlier Bone Color Set was edited.
  - Opening another file during a session (Open, Revert, New) no longer counts as a crash. The session goes on in the new file with all your colors,
    and a note in the Editor says so.
  - After a crash, the last edits left over after Quit no longer win over a newer checkpoint ("Keep Undo History With Project"), and a lock file that
    was cut off halfway no longer looks like a crash.
  - Start Editing and Send to Editor keep the previous working session until the new one is written. Send to Editor no longer deletes a working
    session that waits for Resume or Discard, and no longer starts over a running session.
- **Editor:**
  - The Quick Tweaks sliders leave a color you changed by hand alone until all of them are back at neutral. Theme Undo and Redo set them to neutral.
  - Theme Undo right after a change undoes only that change, and Redo brings it back.
  - "Reset to Snapshot" restores everything its color picker changed, shading and included colors too. On Element and Object Selection it no longer
    makes up new colors. "Reset Face Alpha" brings back the alpha from the start of the session and keeps your colors.
- **Saved data:**
  - A new, empty scene no longer empties your favorites and Scheduler slots. The Scheduler runs there too, and Quit respects it.
  - Two Blenders open at the same time no longer write over each other's palettes, favorites, Scheduler slots and settings. What one of them changed
    stays when the other saves, also a palette both added at the same time.
  - A preset, palette, Switcher or settings file that another program holds for a moment is no longer written over with almost nothing. A damaged
    Switcher or settings file is kept as a ".broken" copy instead of being written over.
  - A palette library that cannot be loaded shows a red box above the palettes. Until it loads, palette changes are not saved, and you now know it.
  - Add, Duplicate and Mix in a locked palette keep their colors instead of saving grey.
  - Importing presets: a number as name or group no longer breaks the list. Preset and palette files saved with a BOM or as UTF-16 can be imported.
  - Data Cleanup clears its ticks after a run and at start. Favorites and Scheduler slots deleted there no longer come back with the next save or
    start, and the Scheduler box switches the Scheduler off and leaves the theme on screen alone. Below Blender 4.2 the question says what will be
    deleted, and it removes its last two leftover files, so the ThemeMate folder can go when everything is ticked.
  - Session folders are no longer deleted while another Blender has a session open in them or while they hold the way back of a preview. "Delete the
    old folder" also keeps a folder with a set-aside project.
  - A saved .blend no longer holds the paths of your themes, Scheduler slots, backups and Labs files, which carried your user name. ThemeMate fills
    them in again after opening the file. The Changelog and the theme comparison are no longer saved into it either.
- **Outside files:**
  - A damaged or password protected ZIP gives a message instead of a Python error: at install, in the Converter and in both backups.
  - The Library Upgrader lists the themes Blender ships (3.3 to 4.1) without a tick and only writes a copy of them to your presets. "Replace Originals"
    no longer deletes them from the installation, and it no longer comes back ticked from a saved .blend.
  - A Theme Backup restores theme packages only. A backup that would replace an add-on or a whole extension repository is refused as soon as you pick
    it. Restoring no longer syncs all online repositories, and without "Overwrite Existing" an installed theme package stays as it is.
  - "Generate from Image" gives the right colors for 16-bit and float images.
  - A theme name with a tab or a name Windows keeps for itself (CON, NUL.txt, COM¹) gives a working file name in Rename, Export, the Converter, Publish
    and the Remixer. Long Remixer names are shortened.
  - Installing an extension theme no longer empties your clipboard. Only a failed install still borrows it for a moment, and text you copied comes
    back.
  - The panels, the header and the Switcher no longer read files on every redraw, so a session folder on a network drive no longer slows Blender down.
- **Small things:**
  - A fresh Remixer asks you to pick both themes instead of saying both slots use the same one.
  - Marking the colors of Properties, File Browser or Spreadsheet as Done no longer makes them disappear from the Editor.
  - The Night Owl no longer shows up in the middle of the day after opening a file.
  - Messages say what happened: a Library Upgrader run with failures is a warning, an installed theme that could not be previewed says so, and a
    checkpoint, Text Style restore or preset delete that did not work no longer reports success.
  - Group dropdowns of the Editor presets keep their names, also with non-English characters.
  - Starting Blender no longer removes a folder in the session folder only because of its name.
  - A new Publish dialog no longer starts with the tagline, version, tags or Min. Blender of the theme published before, and Publish in a running
    session always publishes that session.
  - Ctrl+Z: Preset and Quick Tweaks buttons no longer add an empty step to Blender's history, and after a Background or Selection preset it no longer
    sets the Background Type button or the selection swatches in the Advanced editor back.
  - End Preview with the Scheduler on goes straight to a time slot that came due during the preview, without showing the theme from before for a
    moment.
  - Six buttons showed no tooltip, among them Delete in the Switcher, Open Output Folder in the Converter and the All / None / Invert bars in Theme
    Backup and the palette export.
  - **Blender 5.4 (Alpha):** Themes converted from 5.3 to 5.4 get 5.4's new text shadow settings, and themes converted back get the node editor's
    noodle curving.

---

## v1.1.0

*(Blender 5.3 Official Release)*

### Added
- **Sessions:** Start Editing keeps an exact copy of your theme. Quit, Save & Quit, Continue and crash recovery restore exactly that, tweaks included.
- **Editor:**
  - The session header buttons are optional now, one switch each (Editor Options > Session Header), plus an optional "ThemeMate:" label.
  - New header buttons Expand / Collapse All and Jump to Top / Bottom; the jump buttons are also in the Editor panel (Editor Options > Misc).
  - Pin (Important) and Done marks are kept with every checkpoint. Revert to Checkpoint brings them back, Reset to Base Theme clears them.
  - Expand / Collapse All is on every Full Editor page, and each page ends with the editor's name, greyed out.
  - A one-time box above Start New Editing Session asks which notices you want (Starter Guides, Hints).
- **Visual Guide:**
  - The Regions page has an eye on every foldable now (Asset Shelf, Channel List, Scrubbing / Markers, Toolbar / Sidebar).
  - The Info editor page has Preview buttons for Info, Warning and Error, so the icon colors can be checked right away.
  - In the List Item Preview the entries can be renamed by double-click, to try the Item color right there.
- **Hints:**
  - New hints for List Item, Menu Item, Menu Background, Tool (Buttons), Tooltip, Search Match, Alternate Rows and the File Browser page.
  - New hints for sidebar tab colors, Panel Colors in the Top Bar / Status Bar, the Status Bar header, Asset Shelf and Outliner icons.
- **Labs:** Theme Comparison has an "Open in Text Editor" button.
- **Preferences:**
  - "Always Show the Panel" (General) keeps the ThemeMate panel in other editors even without a session. Off by default.
  - "Reset Settings to New Install" (Data) sets all preferences back to a fresh install's; sessions, presets, palettes and slots stay.
- **Converter:** Custom node header colors convert between Blender 4.5 and 5.x, in both directions.
- **Publisher:** An optional "Copyright" field below License, written as year and name ("2026 Your Name"), several holders separated by ";".

### Changed
- **Blender 5.3:** Blender's new sidebar search also finds the ThemeMate tabs in the N-panel.
- **Editor:**
  - The header button that went back to the last checkpoint is now "Revert to Checkpoint"; a real "Reset to Base Theme" can be switched on.
  - Quick Tweaks shows Panel Background Opacity only from Blender 5.0, where the merged panel background exists.
- **Hints:**
  - They show only while the Visual Guide is on (pages without a guide still show theirs).
  - Many hints say more exactly what a color does or does not do, also for older Blender versions (Menu Item, Pulldown, Scrollbar, ...).
  - For Blender 5.3 the State hint explains the new uses of Info, Success and Error, and Common Animation mentions the transparent Playhead.
- **Info editor:** The Message Types hint is more exact, and Info, Console, Preferences and File Browser say on their page that they have no sidebar.
- **Visual Guide:** The Status Message Preview shows only from Blender 4.5, where those colors exist.
- **Publisher:**
  - ID comes before Name, in the dialog and in the manifest, as in other extensions.
  - The suggested ZIP name is built from the ID and the version, no longer from the Name.
- **Preferences:**
  - Switcher / Manager is sorted by where things happen: panel favorites, Browse & Manage Popup and Popup Browser each have a box.
  - The Popup Browser has its own "Favorites per Row".
  - Session/Project Folder has three labeled buttons now (Choose Custom Folder, Open Folder, Use Default) instead of two icons.
  - The Settings Backup buttons are called "Export Selected" and "Restore Selected", because they only act on what is ticked.
  - Data Cleanup says it is optional and that uninstalling leaves your data in place.
  - New installs start with Jump to Top / Bottom off and the sidebar panels collapsed.
- **Converter:**
  - Converting across 3.6 / 4.0 keeps the Menu Item hover color; very saturated colors cannot be matched exactly when converting up.
  - Going down from 5.3, the File Browser selection colors are taken over from the List Item colors.
- **Blender 5.3:** The stock theme data was checked against the release build, 5.3 is no longer marked Beta.
- **Maintenance:** The source comments were rewritten and tidied, for my own sanity and for yours, should you ever read them.

### Fixed
- **Sessions:**
  - If the old theme cannot be put back, Quit says so instead of claiming "previous theme restored".
  - After Remixer > Send to Editor, Quit brings back your theme from before the remix, even without a Switcher theme.
  - Save as Project and Save & Quit refuse reserved names (CON, NUL, ...) and never overwrite a folder that is not a ThemeMate project.
  - A running theme fade no longer overwrites a new session, and the session info names the right base.
  - Closing Blender with a Remix, Invert or Project Preview open no longer keeps its colors: the old theme returns at the next start.
  - Ctrl+Z no longer ends a running session in the panel, resets Quick Tweaks, switches to Full mode or stops the checkpoint reminder.
  - Ctrl+Z keeps Invert and Remixer state (slots, Auto Apply, mode, balance) and the foldables you opened.
  - While a session runs, other scenes, a second Blender window and the session-folder setting cannot touch it. The message says why.
  - A scene copied during a session is locked like other scenes, and deleting the scene of a running session no longer loses it: it goes on in
    the scene that is left. Before, Quit in a copied scene could replace your theme with Blender's default.
  - Start Editing refuses to start over a working folder it cannot clean up (a stray file in it) and names the file.
  - Delete Project deletes the project you clicked, and Rename takes the pre-conversion backups along.
  - A failed version conversion that could not be undone no longer says "project left untouched". It points to Continue Editing, which restores the
    backup.
- **Scheduler:**
  - Stays on after "Reset Settings to New Install"; a fade that fails at the end is retried instead of counted as applied.
  - Deleting the theme of the slot that is due now applies the due slot instead of the list's fall-back theme.
- **Presets:** Imported editor presets are checked: unusable values are dropped, a preset with nothing usable is skipped, and the message counts them.
- **Settings:**
  - A backup with an unreadable Scheduler slot is refused before it clears your slots.
  - Restoring a backup from another computer says so when its session folder does not exist here.
  - Moving the session folder keeps the pre-conversion backups.
- **Editor:** User Interface foldables in the Done list keep their layout on pages of other editors (for example with Follow Active Editor).
- **Hints:**
  - The "no specific note" box no longer shows under an own hint on the pages of Preferences, Properties, Spreadsheet and File Browser.
- **Preferences:**
  - Every setting is saved in the settings file now, so Settings Backup and a reinstall bring them all back (26 were missing).
  - Before Blender 4.2 the Extension Theme Force Delete switch and the extension count in Backup & Restore are hidden.
  - The page drew nothing in Blender 3.3 to 4.1 (a separator line that only exists from 4.2).

### Blender 5.4 (Alpha)
- 5.4 is its own version now, tagged "Alpha" in the version lists until its data is final.
- Text Style is hidden in the editor from 5.4 on, because Blender moved font size and weight to Preferences > Interface. Sessions and
  Continue leave your font settings alone.
- Themes converted from 5.4 to an older Blender load there and are recognized as the right version.
- Themes without a text style block are not "repaired" on apply.

---

## v1.0.0 Release Version

*V1 got a huge overhaul with many quality-of-life options and functions. They grew out of using 0.9.9 more and more: seeing the need for more
shortcuts, making certain props easier to reach and, in general, making things easier.*

### Added
- **Editor:** Advanced Mode's Editor Grids sets one color across Timeline, Image/UV/Clip or Node grids. UV/Geometry Presets: "Match Colors
  from Selection" copies the 3D Viewport selection colors to the UV/Image Editor. Outlines Selected has a new "Menu Item" link that sends
  the selected outline color to the highlighted row of every menu (Blender 5.x).
- **Visual Guide:** The color overlay (eye icon) also works on the "Theme Space" group of every editor, plus its "Panel Colors" and the "Asset
  Shelf", not only in User Interface. The toggle only shows where it has something to color; other groups outside User Interface follow later.
- **Quick Tweaks:** Tint is available in every Editor Mode and can optionally reach the 3D Viewport background ("Viewport Background", off by
  default). Brightness has its own "Viewport Background" switch, also off by default; each switch carries only its own effect.
- **Presets / Palettes:** The files ThemeMate writes (user presets, the palette library, exports) start with a short "generator" and "about" line,
  so a copy found somewhere else still says what it is.
- **Palette:**
  - Palette Lock (protects colors from overwriting, allows adding, removing, reordering), a Mix button, sorting by name / hue / brightness,
    Up/Down to reorder palettes, a button that opens the library folder.
  - Export, Import and Delete work on several palettes at once in a window that stays open. Import never overwrites existing palettes. A single palette
    is exported the same way (the export icon in each palette row is gone).
  - "Extract from Installed Theme" defaults to Surface Colors Only; the full extraction is optional. "Current Theme" extracts the active one.
  - A button under Remove removes colors that are exactly the same as an earlier one in the palette (same RGB and alpha): the first stays,
    the order is kept.
  - A switch in each palette's header (color ball icon) hides the swatches under a folded palette, so a long list of palettes stays short.
    The choice is remembered per palette.
- **Browser:**
  - Fresh installs preview live: the theme applies at once and a popup asks whether to keep it as "Install Only" (the previous theme comes
    back) or "Install & Apply"; cancel removes the theme again.
  - A theme ZIP with a `blender_manifest.toml` asks where it goes: Extension theme from extensions.blender.org, Local extension (user_default),
    plain preset, or cancel. If an Extension install fails it is installed as a plain preset with a warning.
  - A theme whose name is already installed is asked about in the install popup itself, no popup of its own: "Keep Both" (default,
    a numbered copy) or "Replace" - the replaced theme keeps its favorite star and Scheduler slots, and Cancel leaves it as it was.
  - "Select Multiple" in Browse & Manage Themes and the Popup Browser: add to / remove from favorites and delete many themes at once.
  - Themes are checked before they are applied. What has one obvious fix (a decimal in a whole-number field, a missing `<ThemeStyle>`) is
    repaired in a temporary copy, your file is never rewritten. A file that cannot be repaired is refused with the reason and your current
    theme stays.
  - A theme built for another Blender version can be previewed and converted before install ("Preview", "Preview Converted"). A manifest's
    Blender version limit no longer blocks an Extension install.
  - Deleting the active theme switches to the one above it (Blender Dark if there is none).
- **Preferences:**
  - Theme Fade (on by default) blends into the new theme, Blender Dark included; Scheduler: "Theme Fade on Slot Switch". Popup Width for the
    theme popups.
  - Changing the Session/Project Folder offers to copy your sessions over. Places that must never hold sessions (a drive root, your user
    folder, the Blender config folder) are refused. A reset button next to the field returns to the default location.
  - Timed Project Preview auto-revert (Editor Options). "Verbose Console Output" under General > Troubleshooting (visible with Developer
    Extras on); by default the console only shows errors and warnings.
- **Converter:**
  - Library Upgrader: Extension themes are scanned too ("Create as New File" leaves the package alone, "Replace Originals" patches the XML
    inside it), every theme has a tick box, themes Blender's loader would reject are found and repaired, and a replaced preset keeps its
    favorite and Scheduler slots.
  - Blender 5.3 (Beta) joins the version list. Export Theme has a "Blender Version" dropdown that converts on the way out.
- **Publisher:** optional Website field; tagline, version, name and maintainer are checked in the dialog, with the reason shown under the field.
- **Labs (WIP):** Invert - inverts every color of the active theme, with a Restore Original button and a Send to Editor button that starts an
  Editing Session from the inverted theme. A few elements do not invert cleanly yet.

### Changed
- **Editor:**
  - The ThemeMate panels in other editors (Shader, Image, Sequencer, ...) show up only while an Editing Session runs. Tint moved to the shared Quick
    Tweaks. "Backgrounds & Bars" is now "Background, Headers & Bars". "Save Session as NEW Project" is now "Save Session as Copy": it stores the state
    on screen as a new project and you keep working in the project you are in; that project keeps its last checkpoint, so the copy is a way back if an
    experiment goes wrong. The message says which project you are still in.
  - The Full Editor's Done list is easier to scan: the editor you are working in comes first, followed by a small gap and the line "Marked Done in
    other Editors"; the other editors below follow the order of Blender's own theme editor instead of the alphabet.
- **Palette:** Palettes is its own foldable now. A locked palette cannot be deleted. "Generate from Image" reads a large picture in a
  fraction of the time and memory (a 4K wallpaper used to need about 2 GB for a moment); a picture beyond about 64 million pixels is turned
  down with a message instead of freezing Blender.
- **Switcher:** After Quit with "keep theme active", Current Theme shows "Kept Session Theme" with a warning and a Save as Theme button.
- **Backup & Restore (Themes):** Backup and restore choose themes in a window that stays open (All / None / Invert); the Browser list refreshes
  after a restore; the "built for a different Blender version" hint counts restored Extension themes too.
  Good to know: after a restore a package that extensions.blender.org no longer lists shows as "Orphan" in Blender's Extensions view; it keeps
  working. A restored package built for an older Blender may offer a failing "update" there; leave that button alone.
- **Library Upgrader:** The list is left-aligned. Ambiguous themes are the last block of the same list (not ticked by default), so one selection
  covers everything. A result Blender's loader would still reject is reported as failed and the original stays untouched. Files are replaced
  safely: an interrupted write cannot leave a half-written theme.
- **Theme lists:** Switcher, Base Theme picker, Converter library list, Remixer and Library Upgrader follow the same rules now: the theme folders
  Blender lists (Script Directories laid out as `<dir>/presets/interface_theme` included) plus your user preset folder, top level only;
  Extension themes only from real packages; only real theme files.
- **Preferences:**
  - An "Open" button next to Session/Project Folder opens the folder that is really in use. Folder buttons report a failure instead of ending in a
    Python error. "Find us on" has a GitHub link.
  - In Data Cleanup nothing is ticked by default any more (the saved projects and the Scheduler & Browser State used to be), so deleting data is always
    your own choice.
- **Remixer:** No longer writes a temporary preset into your preset folder. Blender Dark's real colors are used; Dark/Light are labeled
  "[Built-in]" and listed first.
- **Publisher:** "Min. Blender" starts at the version your theme is in (it used to start at 4.2) and offers every version from 4.2 that the
  Converter knows, so a theme from a newer Blender is no longer proposed for conversion down to 4.2. During a running session the dialog
  points out that the last checkpoint is published, not your newest edits.

### Security
- **Backup / Restore:** Theme and Settings Backup validate every ZIP entry before writing, so an archive cannot write outside its target
  folder (path traversal, zip-slip). Entry-count and uncompressed-size limits reject oversized or zip-bomb archives.
- **Privacy:** A .blend does not carry the Theme Switcher's list of every installed theme with its full file path (and so your user name).
  The list is left out while the file is written and put back right after; it is rebuilt from your theme folders when a file is opened.

### Known limitations
- **Two windows, two projects:** the Undo/Redo history and the Checkpoint reminder run on timers, and a timer has no window of its own. With two
  windows that are each in an editing session on a different project, the reminder and the history of the window that is not in front can be
  mistimed. One window, the normal case, is not affected.

---

## v0.9.9 Release Candidate

### Added
- **Palette:** Integrated Palette Companion into Labs → Palettes, dockable in Properties; import .txt/.css/.scss/.ase/.pal or generate palettes from
  images. Popup shortcut remains unbound by default (Preferences → Keymaps).
- **Preferences:** Session Quit Behavior and optional Hard Close recovery in Editor Options; General tab with Panel Order & Location (reorder N-Panel
  foldables and relocate supported ones to Preferences → Themes), Sidebar Panel State on Startup, Labs visibility toggle, and Open Changelog. Keymaps
  tab centralizes Quick Theme Browser and Editor Shortcuts, now included in Settings Backup.
- **Checkpoint Reminder:** Time Since Last Change mode; existing modes renamed General Timer / Auto-Save Checkpoint.
- **Browser/Manager:** Configurable Theme List Rows maximum in Preferences → Switcher/Manager.
- **Converter:** Blender 5.2 property/struct support, upgrade/downgrade corrections, and matching User Interface organization. Rebuilt
  `theme_structure.json` and `theme_version_fingerprints.json` from stock exports for all supported versions (2.80-5.2). Theme Library Upgrader scans
  and converts mismatched library themes in one pass.

### Changed
- **Visual Guide:** Reworked the existing Menu Item / Menu Background Preview to support interactive editing, matching Pie Menu Preview, and added a
  Loop Preview toggle.
- **Naming:** "All in One Theme Toolbox" is now "A Theme Suite for Blender" throughout.
- **Editor:** Quit Session is no longer red. Common Quick Tweaks moved from Labs to Advanced; the Advanced / Full Editor Start Guides are
  shorter; duplicate foldable titles are gone. "Special Modes" is now "Camera / Tracking / Skin", `text_hi` "Info/Stats Text", "Icon Colors"
  "Icons (Colors)".
- **Preferences:** Moved Theme Sync Across Files and Scheduler Location into General / Panel Order & Location controls.

### Fixed
- **Browser/Manager:** Scan only real extension packages to prevent duplicate built-in/installed theme listings (2-3 copies on affected setups).
- **Converter:** Version availability corrected for 27 properties (struct data rebuilt from real exports).
- **Visual Guide:** Stable Pie Menu / Menu Preview popup positions; functional Show Shaded toggle instead of a fixed auto-derived state; grouped edit
  buttons open correctly.
- **Editor Session:** Restore Text Style size/shadow wherever it silently failed despite restoring colors; resolve cross-platform project-name
  collisions differing only in capitalization; deleting a previewed project no longer leaves preview stuck.

---

## v0.9.8 Release Candidate

### Added
- **Editor Session:** Hard-Close Recovery after crashes/task-kills: Resume / Keep as Project / Discard with a header warning icon. Theme Sync carries
  the session theme across files within the same Blender version.
- **Checkpoint Reminder:** Optional (off by default) Save Checkpoint highlight after a configurable interval.
- **Converter:** Optional Blender-version suffix in Install → Convert Dialog.

### Changed
- **Editor:** Per-project Undo/Redo stacks let Hard-Close Recovery restore the freshest state; Advanced/Full Editor Text Style uses Master/Individual
  modes, like Shading.

### Fixed
- **Scheduler:** Loads correctly on Blender ≤4.5.
- **Browser/Manager:** Renaming preserves Favorites membership.
- **Advanced:** 48 color fields showed values that did not match the applied theme; corrected.
- **Visual Guide:** Hide the crashing Progress Bar preview before Blender 4.0; colors remain editable.

---

## v0.9.7

### Added
- Theme rename in Browser (user preset themes only).
- Undo/Redo stack with debounce, Visual Guide pause, and auto-cleanup on session end.
- Scheduler - Restore Previous Theme on disable; startup/scheduled switches now post a quick statusbar info.

### Changed
- Quit Session dialog reworked - empty project name quits without saving, filled field saves as project.
- Moved Text Style to the Editor Section dropdown.

### Fixed
- **Converter:** XML output quality & migration accuracy improved; added post-migration cleanup and 4.5→5.0 upgrade defaults.
- Critical - fixed blank Full Editor on Blender 5.1+ and a crash opening the New/Unsorted foldable.

---

## v0.9.6

### Added
- Overwrite Protection for Preview Mode - locks Switcher/Browser/Install while a Project Preview is active.
- **Advanced:** Reset logic for Global Tint; Lighten Current added as the logical opposite of Darken Current.
- Scheduler can now alternatively live in Preferences / Themes.

### Changed
- Presets now allow user-created data in every category; shipped presets can be hidden and restored. Exportable/shareable.

### Fixed
- Converter - 5.x upgrades now correctly apply Navigation/Tab colors.
- UI Scale not restored on session quit in some cases.
- **Scheduler:** Add Slot button is full width once Max Slots is reached.

---

## v0.8.4 - v0.9.1

### Added
- **Advanced:** Global Tint (tints only, no value/brightness change), Bone Color Fill (generates tones from the Master Color prop automatically),
  and Overall Shading Versus Mode.
- Publisher - Quick Publish: packs Theme Projects as Extension files.
- Labs Section - feature preview area (Theme Comparison/Differ, plus placeholders).
- Converter integration into the Install flow - version mismatches trigger a conversion dialog.
- Scheduler toggle positioning option and optional button background.

### Changed
- Converter - added Library Picker as an alternative source.

### Fixed
- **Editor UI:** Expand/Collapse All no longer triggers accidentally when clicking Revert to Previous Snapshot; rare case where Full Editor's Marked
  Done didn't work properly.

---

## v0.7.0 - v0.7.3

### Added
- Converter Core - struct definitions and fingerprint-based version detection.
- Theme Browser Popup - Full, Favourites Only, and Browser Only modes. (callable via shortcut)
- Preset Data Packs - including Darken Current and Desaturate Current.
- Expand/Collapse All - available on both editors.
- Quick Save Snapshot / Revert to Previous Snapshot shortcuts during active sessions.
- Text - Inactive Tab in Advanced.
- **Scheduler:** Overwrite Guard (manual theme changes while Scheduler is running trigger a popup) plus additional icons for different states.

### Changed
- **Editor UI:** Viewport Background (Gradient) - Single Color mode now shows one Color prop; moved Text Style to the bottom of the Editor section and
  added a Master prop.
- Advanced: added opt-in / opt-out options for combined props.

### Fixed
- Overall UI Roundness now resets to correct snapshot values.
- Backup & Restore now shows the correct result after scanning.

---

## v0.6.0 - v0.6.8

### Added
- Project Preview, Rename, and Duplicate functions in Saved Projects.
- Backup & Restore core.
- Preview Base Theme - selecting a Base Theme applies it immediately, with a Revert button.
- **Editor UI:** Interface Scale Slider (quickly enlarge the UI to inspect elements; two reset options, a session start remembers your scale),
  Editor-Aware Filtering (filters editor properties by the currently active editor), and completely dismissable Start Guide notes.
- Advanced Editor - combined props for faster broad changes.
- Additional preview elements within User Interface foldables.

### Changed
- Switcher, Scheduler, and other modules lock and pause during an active Editing Session.

### Fixed
- Pin Important / Mark Done not working correctly when un-pinning or un-done-marking.

---

## v0.4.0 - v0.5.1

### Added
- **Browser/Manager:** Extension Theme Force Delete; added a setting to configure Favorite Themes slots per row.
- **Scheduler:** Quick Toggles (Viewport Header and panel foldable), and up to 8 slots - sleeps exactly until the next slot is due instead of polling.
- Editor: Project Progress / Organisation - Pin Important / Mark Done.

### Changed
- Quitting an Editor Session now restores the theme active before the session started.
- Visual Guides: props are now editable while a guide is active; untouched props revert on deactivation.

---

## v0.3.0 - v0.3.2

### Added
- **Editor:** First groundwork of the Editor, including the Custom Session Folder Path option.
- **Visual Guides:** First version of the temporary color overlays to locate specific props faster.
- **New / Unsorted:** A foldable that collects theme properties ThemeMate does not know yet (for example from a newer Blender), so nothing
  gets lost. (started at 4.5 and 5.x became a thing)
- **Switcher / Manager:** Installing `.zip` and Extension theme packages (`.xml` always worked).
- Favorite Themes - pinable in the Manager/Browser and/or the Panel.

---

## v0.2.2 - v0.2.8

### Added
- **Switcher / Manager:** Core, listing the themes from Blender's interface preset folder.

### Changed
- **Manager / Browser:** Now also scans installed Extension Themes (the first versions only looked in the preset folder).

---

## v0.0.1 → v0.2.0

### Note
ThemeMate started small and mostly for my own use: a panel with a handful of presets I had built (Icons, Background, etc.). You laid one onto
your theme and saved it with Blender's own theme menu. No editor, no switcher yet. This was the seed everything else grew from.

---

HERMONY / L4vill3
hermonycreative@gmail.com


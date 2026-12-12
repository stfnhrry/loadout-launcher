# Changelog

All notable changes to Loadout Launcher are listed here. Versions follow [Semantic Versioning](https://semver.org/);
release tags are `v<version>`.

## 2.0.0 (first public release)

The first release for everyone.

### The window
- Four screens along the top: Projects, Library, Engines and Fab, with Downloads and Settings beside them.
- One search box. It filters the Projects or Library screen as you type and lists matches on the other screens; Ctrl+K
  opens it as a command palette for projects, engines, assets and commands. Ctrl+1 to Ctrl+6 go to the screens.
- A click on a project, a pack or an engine shows its details in a panel at the right. Double-click or Enter does its main
  action, and right-click or the Menu key opens its menu.
- Light and dark themes, following Windows or chosen in Settings, and Windows' contrast themes.
- Everything can be reached with the keyboard, and cards, buttons and results are named for a screen reader.

### Engines
- Finds engines from the Epic Games Launcher and registered source builds, and lists source builds whose editor is not
  built yet. Engines elsewhere can be added, and any engine hidden or removed from the list.
- Engine cards with size (measured again when the engine changes), plugin count, Show in File Explorer and What's new.
- Engine details list the plugins added to each engine and where they came from (Fab or the launcher, this app, or
  installed separately).
- Install engine… installs a version from Epic with only the parts you tick (target platforms, debug symbols, starter
  content and the like), after an optional sign-in to Epic for engines on Epic's own page. The download runs in
  Downloads, can be stopped and resumed, and moves to another of Epic's servers when the one in use stays slow.
- An engine the app installs is entered in Epic's launcher's records where that launcher is installed, so the launcher
  lists it too; a copy of the records as they were is kept first.
- After an install the app offers to run the engine's prerequisites installer, as Epic's launcher does.
- Verify… reads every file of an engine against Epic's list and downloads again any that are damaged or missing.
- Engine updates: Updates > Engine updates… compares each engine with the build Epic serves (and, if turned on, once a
  day); updating downloads only the changed files and swaps them in, putting the old ones back if that cannot finish.
- Uninstall… removes any engine, whoever installed it, to the Recycle Bin when it can take it, and takes it out of
  Epic's launcher's records.

### Projects
- Pins, categories as tabs, hidden folders, and projects added from anywhere.
- Sort by last opened, name, size or engine, in either direction; filter by engine; cards or a list; total size.
- Project details, copy path, clone to a new folder, and cleaning Intermediate and DerivedDataCache to the Recycle Bin.
- A project's details list the engine plugins it turns on and the packs added to it, and a pack can be taken out again.
- Launch UE starts an engine without a project.
- Open solution opens a C++ project's Visual Studio solution; Generate project files runs the engine's UnrealBuildTool
  and shows what it printed if it fails; Open in another engine… opens a project in another installed engine.
- `.uproject` files can open with the app from File Explorer (Settings > Engines, off until turned on), each in the
  engine it was made with, with Generate project files and Open in another engine… on their right-click menu.
- Launch presets: Open with on a project and Launch with on an engine start the editor with a named set of arguments
  (DirectX 11 or 12, Vulkan, the log window, a windowed game). The list is yours to edit in Settings, and a project
  remembers the preset it was last opened with.

### Library and Fab
- One grid for what you own on Fab and, optionally, your own asset library: any folder, cataloged where it is. Each
  folder or archive in it is a pack, the app writes nothing into it, and a folder of packs can be marked as a group.
- Tabs for assets, plugins, templates and source files, with an action that fits each: Add to project, Install to engine,
  Create project, Open folder. A pack that is an archive is known for what it is from the list of files inside it.
- Cards in five sizes or a list, sorted in either direction. A card says when a pack is downloaded, installed in an engine
  or has an update. Categories are shown in Fab's names.
- A local pack's category can be chosen on its detail sheet, and no scan or Fab sync changes it afterwards.
- Favorites, notes and hiding for Fab items; search that says when it matched a file inside a pack.
- Find missing covers looks inside your packs for a picture and, only if you say yes when it asks, searches Fab by title.
- A scan says when packs are no longer in the library folder and offers to remove them from the catalog.
- A pack starts in the category Fab gives it when you own it there, and otherwise in one guessed from general words in
  its name. A category you choose is never changed.
- Fab sign-in and sign-out on Fab's own page in the app; downloads checked against Fab's checksums; a version picker grouped by Unreal
  Engine 5 and 4 that marks versions fitting your engines.
- The Fab sign-in is kept in the Windows account's local app data, outside Documents, so a OneDrive backup never uploads it.
  The Fab window saves no passwords, and a link from Fab to another site opens in your own browser.
- Import from Vault cache copies items the Epic Games Launcher downloaded into your library folder (it copies, never moves).
- From a pack kept as an archive, Add to project, Install to engine and Create project unpack only the files they need,
  say how far the unpacking is, and write each file once.
- Add to project never overwrites, and keeps a record of every file it put into a project.
- Add to project uses the copy made for the engine nearest the project's, and says which. When Fab lists a nearer version
  of a pack you own than the copy you have, it offers to download that one and add it in one go.
- Cover thumbnails that no card uses any more are cleared after a scan or a Fab sync.

### Plugins in engines
- Install a plugin from Fab or your asset library into one or more engines, the way the Epic Games Launcher does. A
  plugin from Fab downloads straight to the engine's drive and is moved into place in one step.
- Remove a plugin to the Recycle Bin, after saying which projects use it.
- Check for plugin updates (on request, or after a Fab sync if turned on), update with the previous version kept, and
  restore it.
- Rebuild a plugin's C++ code for another engine with RunUAT BuildPlugin.

### Downloads
- A Downloads screen: one download at a time with a queue, stop and resume, try again, and a local history. A running
  download shows its percent, speed and time left, on the screen and in a small panel under the Downloads button.

### For AI agents
- Agent access, off until turned on in Settings: `loadout.exe`, a command line beside the app that answers in JSON, and
  the same commands as an MCP server (`loadout mcp`) for agent apps. One switch lets agents read (engines, projects, the
  library's catalog, what you own on Fab); a second lets them add a pack to a project, download an owned item from Fab,
  scan the library, open a project and launch an engine. Adding and downloading show a plan first.
- Nothing that deletes, changes an engine or touches the Fab sign-in is offered to agents, and every change one makes is
  listed in Settings. A skill file for agents is in `skills/loadout-launcher`.

### For everyone
- First-run setup in four steps; works without an asset library, without Fab, and without 7-Zip installed.
- Deleting always asks first, says the size, and uses the Recycle Bin.
- Settings and the app's other saved state are written so that a crash or a power cut cannot leave a file half-written.
- Opt-in check for new versions (off unless turned on), with Check now in Settings.
- Per-user setup program (no administrator rights, and it can install silently), portable zip and SHA-256 sums.
- If the app closes on an error, the next start says so and shows a report to copy or save; Report a problem in Settings
  writes one too. File paths are taken out of it, and the app sends nothing: you do, if you choose to.
- No telemetry: see PRIVACY.md. The hosts the app may contact are listed there; this release adds Epic's sign-in page,
  account service and launcher service, used only for engines and only after you sign in to Epic for them.

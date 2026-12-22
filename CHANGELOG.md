# Changelog

All notable changes to Loadout Launcher are listed here. Versions follow [Semantic Versioning](https://semver.org/); release tags are `v<version>`.

## 2.2.3

This update fixes engine updates that were offered again after they were installed, and makes them much faster to prepare.

### Engines and plugins
- An engine update is no longer offered again after it's installed. This happened with Epic's latest build of Unreal Engine 5.9.0, which doesn't change the version file inside the engine.
- Calculating an engine update's size, installing the update and starting a verify no longer pause for up to a minute while the app checks the engine's folders.

## 2.2.2

This update protects project edits, improves recovery from interrupted updates and fixes settings that could be lost during startup.

### Projects and assets
- Removing a pack now checks files again after you confirm. It keeps files edited while the dialog was open and catches same-size edits made immediately after copying. If the app can't read the history of what it added, it leaves the history and project alone.
- Pinning a project or changing its category works on the first try after a refresh. Saving a preference while projects are loading preserves existing settings.
- A project with a missing or unreadable engine association no longer picks up the version of an unrelated engine.
- Import from Vault cache leaves an existing folder named `<pack>.copying` alone. Numbered RAR volumes appear as one pack, and an unreadable archive gets a clearer error message.

### Engines and plugins
- A plugin update keeps the earlier rollback copy until the new version is in place. If a file is locked or the Recycle Bin can't take the previous copy as expected, the app restores the installed version and keeps the download for another try.
- Engine updates keep the installation record and engine files together if an update fails. Uninstall refuses an engine folder that links to another location.
- Installing a plugin from your library now runs in the background. The install dialog no longer promises an install when every engine is unavailable.

### Downloads and privacy
- An unfamiliar queue entry no longer hides the other downloads. Resume gives a more accurate speed and time estimate by excluding files already on disk.
- Downloads reject conflicting file names and linked folders. Two Fab listings with similar names and IDs get separate download folders.
- Temporary Epic service errors no longer clear a saved engine sign-in. The app keeps rejected refresh tokens out of the error log and checks that update links lead to this project's GitHub releases.
- Problem reports also mask the PC name and short Windows account names in error details.

### Agent commands
- `list-engines` and `launch-engine` accept engine labels such as `UE 5.8` and `UE_5.8` as well as `5.8`.

## 2.2.1

A small fix release for the download queue.

### Fab downloads
- A Fab item waiting to download for one project is no longer dropped from the queue when you download and add it to another project. Different versions of an item can now be queued together as well.
- Removing a download from the queue no longer offers to delete files that another queued download needs.

## 2.2.0

A stability and security release. Agent access is more tightly controlled, Fab downloads now handle multiple engine versions and updated builds correctly, and a wide range of reliability issues has been resolved.

### Security
- Reading a project's Git status could run a program named in the project's own Git configuration. More of those settings are now refused, and a repository is never read when its configuration names a program.
- A plugin pack whose description file is named so as to escape its folder is refused.
- The app accepts agent requests only from its own `loadout.exe`. Any other program that tries the connection receives no answer, and the attempt is noted in Agent activity.
- A problem report now also removes quoted paths that contain an apostrophe and long-form network paths.

### Agent access
- The two switches in Settings > Agent access now belong to your Windows account instead of the data folder. If they were on, open Loadout Launcher once after updating and they are carried over for the default data folder (`Documents\Loadout Launcher`). For a data folder set with `UAL_DATA_HOME`, turn them on again in Settings.
- Every change an agent requests (adding to a project, a Fab download, a library scan, opening a project, launching an engine) is now performed by the app itself, which starts minimized if it isn't running.
- Each change is recorded in **Agent activity** when it starts and again when it ends, together with the program that requested it, so a change is on record even if the agent is stopped partway. If Agent activity can't be written, the change isn't made.
- A data folder that is deleted and created again starts with agent access off.
- An agent can no longer download a Fab item that is already in your download queue.
- Settings, the README and SECURITY.md now state clearly that the switches govern what agents do through Loadout Launcher and are not a sandbox for an agent that can run other programs.

### Fab downloads
- Versions of a Fab item for different engines are now kept side by side, each in its own folder. Previously, downloading a second version mixed its files into the first version's folder.
- Add to project now checks Fab for a newer build of the downloaded version and offers it. The new build replaces the downloaded one, and files it no longer contains are removed.
- Add to project's offer of a closer version from Fab no longer closes the app when Fab returns an unexpected response.
- Fab downloads now work when the data folder is on a network share.
- A download whose server stops responding partway is retried after a minute instead of holding up the queue.
- A download that adds itself to a project no longer ends as failed when the project already has every file.
- A copied Fab download folder is no longer counted as a second download.

### Fixed

**Startup and settings**
- When Loadout Launcher can't start, it now explains the problem and names the data folder involved.
- A damaged or incomplete file of the app's own (settings, the download queue, a cache) no longer prevents startup or closes a screen. Settings that can't be read are kept beside the new ones.

**Engines**
- The window no longer freezes while an engine installs, and an install interrupted just before completion can now finish.
- An engine can no longer be installed into a folder that is a link to another folder, which the install would have removed.
- Requesting Verify twice on the same engine no longer closes the app, and Verify now repairs a damaged file that is read-only.
- Uninstalling a source build now lists the projects inside its folder that would be removed with it.

**Plugins**
- A pack containing two plugin descriptions is installed once, and a read-only leftover from an earlier attempt no longer blocks every retry.
- A plugin update confirms the new version is complete before the previous version is removed, and says when that version will be deleted permanently.

**Projects**
- Add to project records what it is adding before it copies, so an addition interrupted partway can still be removed from the project's details.
- Add to project now works from a library reached through a linked folder.
- When the list of additions to projects can't be written, the message names the file.
- Clone names the linked folders it leaves out, and Clean recognizes an open editor by the start of its name.

**Library**
- A single malformed file (an engine version that isn't a version, or a project or plugin description of the wrong shape) no longer stops a library scan, a Projects refresh or opening a `.uproject` file.
- Notes on a pack are saved when its details close.
- Ctrl+F on a Library card now goes to the search box and no longer toggles Favorite.
- A pack that is no longer a plugin or a project stops being listed as one after the next full scan.
## 2.1.0

Adds support for Epic's newer launcher, the Epic Games Launcher Preview.

- Engines installed by the Epic Games Launcher Preview are listed, launched, verified and updated like any other engine.
- An engine that Loadout Launcher installs, updates or uninstalls is kept in sync with the Preview's list of installs. The Preview lists it, can launch and verify it, and removes it from its list once it is uninstalled. The uninstall dialog says so.
- An engine installed by Loadout Launcher shows its size in the Preview and in Windows' Installed apps.
- After an engine update, the engine's prerequisites are run again only when their installer has changed, and Loadout Launcher no longer offers prerequisites the Preview has already run.
- An engine that Epic's launcher installed and registered by its version is no longer labeled a source build.
- On a PC with the Preview, Loadout Launcher no longer offers to open `.uproject` files after an engine install, and Settings notes that the Epic Games Launcher opens them while the switch is off.

## 2.0.1

Clearer wording throughout the app.

- The text on every screen has been rewritten to be shorter and plainer: everyday words (Refresh, Synced, available, daily), contractions, "the Epic Games Launcher" for Epic's launcher, and confirmations that say what will happen.
- Settings > Appearance now offers Match Windows as the first choice for both the color theme and the language. The lines under switches that only said they were off have been removed.
- When Windows doesn't allow Loadout Launcher to write to a folder, the message now says you don't have permission to change it.
- The German, Spanish, French, Japanese, Korean, Brazilian Portuguese and Simplified Chinese translations have been updated to match the new text.

## 2.0.0 (first public release)

The first public release of Loadout Launcher.

### Interface
- Four screens along the top (Projects, Library, Engines and Fab), with Downloads and Settings beside them.
- A single search box that filters the Projects or Library screen as you type and lists matches from the other screens. Ctrl+K opens it as a command palette for projects, engines, assets and commands, and Ctrl+1 to Ctrl+6 switch screens.
- Clicking a project, a pack or an engine shows its details in a panel on the right. Double-click or Enter performs its main action, and right-click or the Menu key opens its menu.
- Light and dark themes, either following Windows or chosen in Settings, plus support for Windows' contrast themes.
- Full keyboard access, with cards, buttons and results named for screen readers.

### Engines
- Detects engines installed by the Epic Games Launcher and registered source builds, including source builds whose editor hasn't been built yet. Engines in other locations can be added, and any engine can be hidden or removed from the list.
- Engine cards show size (measured again when the engine changes) and plugin count, with Show in File Explorer and What's new.
- Engine details list the plugins added to each engine and where they came from (Fab or the launcher, Loadout Launcher, or installed separately).
- Install engine… installs a version from Epic with only the components you select (target platforms, debug symbols, starter content and so on), after an optional sign-in to Epic on Epic's own page. The download runs in Downloads, can be stopped and resumed, and switches to another of Epic's servers when the current one stays slow.
- An engine installed by Loadout Launcher is registered in the Epic Games Launcher's records where that launcher is installed, so the launcher lists it too. A copy of the records as they were is kept first.
- After an install, Loadout Launcher offers to run the engine's prerequisites installer, as the Epic Games Launcher does.
- Verify… checks every file of an engine against Epic's manifest and downloads again any that are damaged or missing.
- Engine updates: Updates > Engine updates… compares each engine with the build Epic currently serves (and, if enabled, checks once a day). Updating downloads only the changed files and swaps them in, restoring the previous files if the update can't finish.
- Uninstall… removes any engine, however it was installed, to the Recycle Bin when the Recycle Bin can take it, and removes it from the Epic Games Launcher's records.

### Projects
- Pins, categories as tabs, hidden folders, and projects added from any location.
- Sort by last opened, name, size or engine, in either direction. Filter by engine, view as cards or a list, and see the total size.
- Project details, copy path, clone to a new folder, and cleaning of Intermediate and DerivedDataCache to the Recycle Bin.
- A project's details list the engine plugins it enables and the packs added to it, and a pack can be removed again.
- Launch UE starts an engine without a project.
- Open solution opens a C++ project's Visual Studio solution. Generate project files runs the engine's UnrealBuildTool and shows its output if it fails. Open in another engine… opens a project in a different installed engine.
- `.uproject` files can be opened with Loadout Launcher from File Explorer (Settings > Engines, off by default), each in the engine it was made with, with Generate project files and Open in another engine… on the right-click menu.
- Launch presets: Open with on a project and Launch with on an engine start the editor with a named set of arguments (DirectX 11 or 12, Vulkan, the log window, a windowed game). The list can be edited in Settings, and each project remembers the preset it was last opened with.

### Library and Fab
- One grid for everything you own on Fab and, optionally, your own asset library: any folder, cataloged in place. Each folder or archive in it is a pack, Loadout Launcher never writes into it, and a folder of packs can be marked as a group.
- Tabs for assets, plugins, templates and source files, each with a fitting action: Add to project, Install to engine, Create project or Open folder. A pack stored as an archive is identified from the list of files inside it.
- Cards in five sizes or a list, sortable in either direction. A card shows when a pack is downloaded, installed in an engine or has an update. Categories use Fab's names.
- A local pack's category can be set on its detail sheet, and no scan or Fab sync changes it afterwards.
- Favorites, notes and hiding for Fab items, and search that indicates when it matched a file inside a pack.
- Find missing covers looks inside your packs for a picture and searches Fab by title only if you agree when asked.
- A scan reports packs that are no longer in the library folder and offers to remove them from the catalog.
- A pack starts in the category Fab gives it when you own it there, and otherwise in one inferred from general words in its name. A category you choose is never changed.
- Fab sign-in and sign-out happen on Fab's own page inside the app. Downloads are verified against Fab's checksums, and the version picker is grouped by Unreal Engine 5 and 4 and marks the versions that fit your engines.
- The Fab sign-in is stored in the Windows account's local app data, outside Documents, so a OneDrive backup never uploads it. The Fab window saves no passwords, and links from Fab to other sites open in your own browser.
- Import from Vault cache copies items downloaded by the Epic Games Launcher into your library folder. Items are copied, never moved.
- For a pack stored as an archive, Add to project, Install to engine and Create project extract only the files they need, report extraction progress, and write each file once.
- Add to project never overwrites existing files and keeps a record of every file it adds to a project.
- Add to project uses the copy made for the engine closest to the project's and says which one it is. When Fab lists a closer version of a pack you own than the copy you have, it offers to download and add that version in one step.
- Cover thumbnails that are no longer used by any card are cleared after a scan or a Fab sync.

### Plugins in engines
- Install a plugin from Fab or your asset library into one or more engines, the same way the Epic Games Launcher does. A plugin from Fab downloads directly to the engine's drive and is moved into place in one step.
- Remove a plugin to the Recycle Bin, after being shown which projects use it.
- Check for plugin updates (on request, or after a Fab sync if enabled), update with the previous version kept, and restore the previous version.
- Rebuild a plugin's C++ code for another engine with RunUAT BuildPlugin.

### Downloads
- A Downloads screen with one download at a time and a queue, stop and resume, retry, and a local history. A running download shows its progress, speed and time remaining, both on the screen and in a small panel under the Downloads button.

### AI agent access
- Agent access is off until enabled in Settings. It provides `loadout.exe`, a command line beside the app that answers in JSON, and the same commands as an MCP server (`loadout mcp`) for agent apps. One switch lets agents read (engines, projects, the library's catalog, what you own on Fab). A second lets them add a pack to a project, download an owned item from Fab, scan the library, open a project and launch an engine. Adding and downloading show a plan first.
- Agents are never offered anything that deletes, changes an engine or touches the Fab sign-in, and every change an agent makes is listed in Settings. A skill file for agents is included in `skills/loadout-launcher`.

### General
- First-run setup in four steps. The app works without an asset library, without Fab, and without 7-Zip installed.
- Deleting always asks for confirmation, states the size, and uses the Recycle Bin.
- Settings and the app's other saved state are written so that a crash or power loss can't leave a file half-written.
- An opt-in check for new versions (off by default), with Check now in Settings.
- A per-user setup program (no administrator rights required, with silent install supported), a portable zip, and SHA-256 checksums.
- If the app closes because of an error, the next start says so and shows a report to copy or save. Report a problem in Settings creates one too. File paths are removed from the report, and the app sends nothing itself; sending it is your choice.
- No telemetry; see PRIVACY.md, which lists every host the app may contact. This release adds Epic's sign-in page, account service and launcher service, used only for engines and only after you sign in to Epic for them.

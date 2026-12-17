# Privacy

Loadout Launcher collects nothing about you. There is no telemetry, no analytics, no crash reporting, no account and no
advertising identifier. Nothing you do in the app is sent to its authors or anyone else.

Everything the app knows stays on your PC: in the data folder (`Documents\Loadout Launcher`, or wherever `UAL_DATA_HOME`
points), in the Fab window's browser profile (`%LOCALAPPDATA%\Loadout Launcher\BrowserProfile`), in the Epic sign-in for
engines if you use it (`%LOCALAPPDATA%\Loadout Launcher\epic-engines.dat`, encrypted for your Windows account), and in
the small `.ual-install.json` and `.ual-engine.json` files it leaves beside plugins and engines it installs. It reads
your asset library folder and writes nothing into it.

## What it connects to, and when

The app only goes online for the things below, each started by you, or by one of the two update checks if you turned it
on: the check for new versions of the app, and the daily check for newer builds of your engines.

| Host | When | What is sent |
| --- | --- | --- |
| `www.fab.com` and the pages it loads (Epic's sign-in pages and Fab's own resources) | When you open the Fab screen, sign in, sync your Fab library, download from Fab, install or update a plugin from Fab, check for plugin updates, add to a project a pack you own on Fab whose versions there may fit the project better than the copy you have, or say yes when Find missing covers asks to search Fab | What fab.com's own pages send. The Fab window is an embedded Microsoft Edge (WebView2) browser on fab.com, so Epic's privacy policy covers what happens there. The app reads your owned items, the versions Fab lists for an item and its download details through that signed-in session. Find missing covers first looks inside your own packs; only if you then say yes when it asks does it send the titles of the packs in your asset library that still have no cover to Fab's search, one at a time, to look for a listing of the same name. |
| `media.fab.com` | When the Library shows Fab cover images | Plain image requests. The images are kept in `Cache\Thumbs` so they are not fetched again, and cleared from there once no card uses them. |
| Epic's download servers, as Fab or Epic's launcher service names them for each download (for example `epicgames-download1.akamaized.net`, `egdownload.fastly-edge.com`, `egs-cloudfront-chunks.epicgamescdn.com`) | When you download from Fab, install or update a plugin from Fab, check for plugin updates (which reads only each plugin's descriptor), or install, repair or update an engine | Requests for the files of the item or engine you chose, carrying the short-lived permission Epic gave for them. |
| Epic's sign-in page: `www.epicgames.com` and the pages it loads | Only when you sign in to Epic for engines, in the app's own window | What you type on Epic's page goes to Epic, as on Epic's website; the app never sees your password. The app reads only the code Epic's page shows once you have signed in. |
| Epic's account service: `account-public-service-prod03.ol.epicgames.com` | Only if you sign in to Epic for engines, which is asked for when you install, repair or update an engine or check for engine updates: when you sign in, when the app needs a fresh token for one of those, and when you sign out | The code Epic's sign-in page gives and then the refresh token, under the Epic Games Launcher's own client name, as Epic's launcher sends them; at sign-out, a request to end the session. |
| Epic's launcher service: `launcher-public-service-prod06.ol.epicgames.com` | While signed in to Epic for engines: when you open Install engine…, install, verify, repair or update an engine, or check for engine updates; and, if you turned on the daily check in Settings > Engines, once a day (when the app starts, and again while it stays open) | Your sign-in's token, with requests for the engines offered to your account, and the file list of the engine you chose. |
| `api.github.com` | Only if you turned on "Check for new versions once a day" (at most once a day), or when you press Check now in Settings | One request for the latest release of the app's own repository. It carries a User-Agent naming the app and nothing else: no version, no identifier, nothing about your library. |

The developer switch `--engine-probe`, which nobody meets in normal use, is a trial of the engine hosts above: it signs
in on Epic's page, reads what is offered for engines and one engine's file list, also asks Epic's catalog
(`catalog-public-service-prod06.ol.epicgames.com`) and license service (`eulatracking-public-service-prod06.ol.epicgames.com`)
about that engine, and ends the session, keeping no token.

A few buttons open a web page in your own browser rather than in the app: See the new version (the release page on
github.com), What's new for an engine (Epic's release notes), the link to Unreal Engine's license in Install engine…
(unrealengine.com) and Open in browser on the Fab screen. What happens there is up to that site
and your browser.

The app never sees your password. For Fab, you sign in on Fab's own page, and the session (cookies) is kept by the embedded browser in
`%LOCALAPPDATA%\Loadout Launcher\BrowserProfile` (with `UAL_DATA_HOME` set, in `BrowserProfile` in that folder). That is
outside Documents on purpose, so that a OneDrive backup of Documents never uploads it. The app does not read those cookies
itself; it asks Fab through the signed-in page. **Sign out…** on the Fab screen clears the profile, and so does deleting
the folder.

For engines, Epic serves builds only to the Epic Games Launcher's own sign-in, so installing or updating an engine asks
you to sign in to Epic once more, on Epic's own page, in a private window that shares nothing with the Fab window and
keeps nothing once it closes. What the app keeps is the refresh token Epic gives, which lasts up to a year, encrypted so
that only your Windows account on this PC can read it, in `%LOCALAPPDATA%\Loadout Launcher\epic-engines.dat` (with
`UAL_DATA_HOME` set, in that folder). It is used for nothing but engines, and never for Fab. **Sign out** in
Settings > Engines ends the session at Epic and deletes the file.

The Fab window does not save passwords or fill in forms. A link on Fab that leads to another site opens in your own browser,
not in the app.

## AI agents

Agent access (Settings > Agent access) is off until you turn it on. It adds no host to the list above and sends nothing
anywhere by itself: `loadout.exe` and its MCP server answer a program on this PC that you started, over that program's
own input and output, and reach the open app over a connection that only your Windows account can use and on which the
app answers only its own `loadout.exe`. No network port is opened.

What you should know is where the answers go next. An AI agent passes what it reads to the AI service it runs on, so
with the first switch on, the names and folders of your engines and projects, the titles, tags, notes and file names in
your asset library's catalog, and the list of what you own on Fab can reach that service when the agent asks for them.
Which agent you use, and what its service does with what it is given, is your choice and is covered by that service's
terms, not by this app. The app never gives an agent your Fab sign-in, cookies or password, and has no command that
reads them.

With the second switch on, an agent can also add a pack to a project, queue a Fab download, scan the library folder,
open a project and launch an engine. A Fab download an agent asks for contacts the same hosts as one you start
yourself. The app makes each change itself and writes it to `Operations\agent-actions.jsonl` in the data folder, with
the name of the program that asked; the two switches are kept in `%LOCALAPPDATA%\Loadout Launcher\agent-access.json`.
Both files stay on this PC.

## Errors and reports

The app writes errors to `ui-errors.log` in the data folder. If Epic rejects a saved engine sign-in, the log uses
a local message so the rejected token stays out of it. The log can contain file paths and other personal details.
Review it before sharing any part of it.

If the app closes on an error, the next start offers a report with the app version, Windows version, error details
and any notes you add. **Report a problem…** in Settings creates the same kind of report. The app masks file paths,
your Windows account name and your PC name in the error details. Your own notes appear exactly as you write them.

You can review, copy or save the report. **Copy and open the issue page** copies it to your clipboard and opens
GitHub in your browser. You decide what to paste and whether to submit it. The app sends nothing automatically.

## Components from Microsoft

The app is built on the Windows App SDK, and its Fab window uses Microsoft Edge WebView2, which is part of Windows 11 (on Windows 10 it is a runtime most PCs already have, and the setup program does not install it). Microsoft
says these components may send diagnostic data to Microsoft, controlled by Windows' own diagnostic data settings (Settings >
Privacy & security > Diagnostics & feedback). The app adds nothing of its own to that.

## Changes

Any change to what the app connects to will be listed here and in the [changelog](CHANGELOG.md).

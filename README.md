# Loadout Launcher

A free Windows app for day-to-day Unreal Engine work, in place of the Epic Games Launcher's library: launch engines, install
and update them, open and organize projects, and browse, download and use the assets and plugins you own on Fab and in
your own asset folders, all in one place.

> Loadout Launcher is an independent community project. It is not made, endorsed or supported by Epic Games. Unreal,
> Unreal Engine and Fab are trademarks of Epic Games, Inc.

It collects nothing about you: no telemetry, no analytics, no account. [PRIVACY.md](PRIVACY.md) lists every site it
contacts and when.

## Download

Windows 10 (version 1809 or later) or Windows 11, 64-bit. Get the newest version from
**[Releases](https://github.com/stfnhrry/loadout-launcher/releases/latest)**:

- **`LoadoutLauncher-<version>-setup.exe`** installs for your Windows account only, with no administrator rights. Running
  a newer one updates it in place.
- **`LoadoutLauncher-<version>-win-x64-portable.zip`** is the same app as a plain folder: unzip it anywhere and run
  `LoadoutLauncher.exe`.

The app is in English, German, Spanish, French, Japanese, Korean, Brazilian Portuguese and Simplified Chinese. The README
that comes with it explains every screen. See the [changelog](CHANGELOG.md) for fixes in each release.

The releases are not code-signed yet, so Windows SmartScreen may say "Windows protected your PC": choose **More info**,
then **Run anyway**. To check that your download is the published file, compare its SHA-256 with `SHA256SUMS.txt` from
the same release:

```powershell
Get-FileHash .\LoadoutLauncher-*-setup.exe -Algorithm SHA256
```

## Problems, ideas and translations

[Open an issue](https://github.com/stfnhrry/loadout-launcher/issues/new/choose). In the app, Settings > Help > **Report a
problem…** masks file paths, your Windows account name and your PC name in error details. Review the report and any
notes you wrote before pasting it into an issue. The app never sends the report itself. The translations were made
by machine, so corrections from people who speak a language are especially welcome.

A security problem should be reported privately: see [SECURITY.md](SECURITY.md).

## Source

This repository holds the releases only. The source code is not public yet.

## License

Loadout Launcher is released under the [MIT License](LICENSE). The components it includes, and their licenses, are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

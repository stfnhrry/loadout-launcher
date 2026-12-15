# Third-party notices

Loadout Launcher is MIT licensed (see `LICENSE`). Its releases include the components below, each under its own licence.
Where a component ships its own licence file, the release carries it in the `Licenses` folder (or, for 7-Zip, in the `7-Zip`
folder beside the app).

| Component | Used for | Licence |
| --- | --- | --- |
| [.NET runtime](https://github.com/dotnet/runtime) | The app runs on it; releases are self-contained. | MIT, © .NET Foundation and Contributors |
| [Windows App SDK](https://github.com/microsoft/WindowsAppSDK) with WinUI 3 | The app's windows and controls. | Microsoft Software License Terms for the Windows App SDK, distributable code; `Licenses\Windows App SDK` holds the terms and Microsoft's notices for the open source parts it contains |
| [Microsoft Edge WebView2](https://learn.microsoft.com/microsoft-edge/webview2/) SDK | The Fab window. The WebView2 runtime itself is part of Windows 11 (and of most Windows 10 PCs) and is not shipped. | BSD-style licence from Microsoft; `Licenses\WebView2` |
| [C#/WinRT](https://github.com/microsoft/CsWinRT) projection (`WinRT.Runtime.dll`, `Microsoft.Windows.SDK.NET.dll`) | Calls from .NET into Windows' own APIs. | MIT, © Microsoft Corporation |
| [Microsoft.Data.Sqlite](https://github.com/dotnet/efcore) | The catalog database. | MIT, © .NET Foundation and Contributors |
| [SQLitePCLRaw](https://github.com/ericsink/SQLitePCL.raw) | The SQLite native bindings. | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), © SourceGear, LLC |
| [Model Context Protocol C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) (`ModelContextProtocol.Core`) | The MCP server that AI agents can connect to (`loadout mcp`), when agent access is on. | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), © Model Context Protocol a Series of LF Projects, LLC |
| [Microsoft.Extensions](https://github.com/dotnet/extensions) (AI, dependency injection and logging abstractions) | Used by the MCP SDK. | MIT, © .NET Foundation and Contributors |
| [SQLite](https://sqlite.org/) | The database engine (`e_sqlite3.dll`). | Public domain |
| [7-Zip](https://www.7-zip.org/) (`7z.exe`, `7z.dll`) | Reading and unpacking archives. | GNU LGPL, with the unRAR licence restriction for the RAR code: the unRAR code may not be used to recreate the RAR compression algorithm. © Igor Pavlov. Full terms in `7-Zip\License.txt`; source code at 7-zip.org |

The setup program and uninstaller are made with [Inno Setup](https://jrsoftware.org/isinfo.php), © Jordan Russell and
Martijn Laan, used under the Inno Setup licence. Its Simplified Chinese messages
(Tools/Languages/ChineseSimplified.isl) are Inno Setup's unofficial translation, maintained by Zhenghan Yang, taken
unchanged from Inno Setup's repository (tag is-6_7_3).

## Not affiliated with Epic Games

Loadout Launcher is an independent community project. It is not made, endorsed or supported by Epic Games, Inc.
Unreal, Unreal Engine, Fab and the Epic Games Launcher are trademarks or registered trademarks of Epic Games, Inc. in the
United States and elsewhere. Assets you get from Fab stay under the licence they came with; this app only helps you find,
store and use what you already own.

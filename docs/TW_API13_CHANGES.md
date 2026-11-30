# vfaux Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/awgil/vfaux> (remote `upstream`, default branch `master`).
- Fork: <https://github.com/EnderWolf50/vfaux> (remote `origin`, default branch `api13`).
- Base: `77b8b67db4ff9feb6b316316b606253ea4244316` ("swap to composite", tag `v0.0.0.10`, 2025-10-31). At this commit `vfaux/vfaux.csproj` uses `Dalamud.NET.Sdk/13.0.0`, `net9.0-windows`, `Version` `0.0.0.0`, and lockfile restore (`vfaux/packages.lock.json`).
- Evidence: the next upstream commit moving `Dalamud.NET.Sdk` is `516addb0a58f3a511a66ad68dca42a4762e5c8a5` ("api14", 2025-12-18), whose first parent is the base. It moves the SDK from `13.0.0` to `14.0.0` and updates `vfaux/packages.lock.json`.
- Submodules: none.
- Other remotes compared: `cycleapple/vfaux` branch `api13-tw` (remote `reference`, merge base `77b8b67db4ff9feb6b316316b606253ea4244316`, tip `be3f90ed2c002f828e4703f96d7db3a2a18b061f`). Its two commits only add Traditional Chinese UI localization, bump `<Version>` (`0.0.0.0` -> `0.0.0.10` -> `0.0.0.11`), and set `RepoUrl`; no Taiwan runtime fixes were required.

## Changes

- Traditional Chinese (Taiwan) interface localization: added `vfaux/Loc.cs`, embedded `vfaux/Localization/zh-TW.json` (9 catalog entries) in `vfaux/vfaux.csproj`, recorded the string audit in `docs/zh-TW-inventory.tsv`, and wrapped player-facing UI/notification/command-help strings in `vfaux/Plugin.cs` and `vfaux/PluginWindow.cs` with `Loc.T`/`Loc.F` (active only when Dalamud's `UiLanguage == "tw"`, falling back to English otherwise). Hard-coded `Punchline` and `Description` in `vfaux/vfaux.json`.

## Build and package

`$DALAMUD_HOME` (machine-local environment variable) points at the Taiwan Dalamud API 13 injector directory. The commands pass it explicitly as `DalamudLibPath`.

Build command, run from the repository root:

```bash
dotnet restore vfaux/vfaux.csproj --locked-mode "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
dotnet build vfaux/vfaux.csproj -c Release --no-restore "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
```

Last verified build: 2026-11-27, commit `77b8b67db4ff9feb6b316316b606253ea4244316` (the source on `api13` is identical to this commit; only docs sit on top of it):

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 0.0.0.0 (upstream leaves `<Version>0.0.0.0</Version>` in `vfaux/vfaux.csproj` and injects a release version via `-p:Version=...` when packaging for distribution).
- Package: `vfaux/bin/Release/vfaux/latest.zip`.
- `latest.zip` SHA-256: `c4533e49f4ba0a9b7bc300563dba9c485b09b3699872cc1c29ba13f55c75ecd3`.
- Signature scan against Taiwan `ffxiv_dx11.exe`: 0 patterns (0 distinct), 0 missing.

## Runtime verification

Confirmed in game: None.

Pending in the Taiwan client:

- Load and reload `vfaux` (Easier Faux Hollows).
- Open the plugin window with `/vfaux` and verify the Debug board and known-pattern tabs render cleanly.
- Open the Faux Hollows (`WeeklyPuzzle`) addon in game and confirm `AddonWeeklyPuzzle->GameBoard[y][x].Button`, `UldManager.NodeList[3]` (background image), `UldManager.NodeList[6]` (icon image), tile `PartId`/`Rotation` decoding, and tile highlight colors (`AddRed`/`AddGreen`/`AddBlue`) work without `Unexpected tile state` or `Inconsistent tile pattern` log errors.
- With Dalamud language set to `tw`, open `/vfaux` and verify the solver checkbox, board tabs, buttons, pattern status text, and `/vfaux` command help display in Traditional Chinese; then switch Dalamud to English and verify the window reverts to English.

## Rebase policy

Do not fast-forward `api13` across the API 14 transition `516addb0a58f3a511a66ad68dca42a4762e5c8a5`; the base is its first parent, so no newer upstream revision stays on API 13. Review and cherry-pick later upstream fixes individually, only once their API 13 compatibility is shown. Keep the base above when rebuilding or distributing this branch.

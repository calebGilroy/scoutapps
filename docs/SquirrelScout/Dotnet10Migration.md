# ScoutApp .NET 10 migration

This guide moves the ScoutApp projects from .NET 8 to .NET 10 while keeping the working .NET 8 state available for comparison and rollback. Follow the phases in order. If a command fails, save its complete output and stop at that phase rather than applying unrelated fixes.

NOTE: these commands are intended for MacOS users only. This has not been tested on Windows whatsoever, but it will be in the near future.

## What is changing

The projects currently target:

| Project | Current target | .NET 10 target |
| --- | --- | --- |
| `2026/ScoutApp/ScoutApp.csproj` | `net8.0` | `net10.0` |
| `2026/ScoutApp.Desktop/ScoutApp.Desktop.csproj` | `net8.0` | `net10.0` |
| `2026/ScoutApp.Browser/ScoutApp.Browser.csproj` | `net8.0-browser` | `net10.0-browser` |
| `2026/ScoutApp.Android/ScoutApp.Android.csproj` | `net8.0-android` | `net10.0-android` |
| `2026/ScoutApp.iOS/ScoutApp.iOS.csproj` | `net8.0-ios` | `net10.0-ios` |

The common project is referenced by all four platform projects, so migrate it with them. Keep the Avalonia package versions synchronized. The current central package file pins Avalonia packages to `11.3.3`; NuGet reports computed .NET 10 compatibility for the Android, iOS, and Browser packages. Keep existing package versions for the first attempt and only change a package in response to a specific restore/build incompatibility.

## Phase 1: Protect the working state

1. In VS Code, open **Source Control** and verify the current branch is `Dotnet10-Migration`. If not, create/switch to your migration branch before editing.
2. Review the changed-file list. Do not discard or commit unrelated changes. Keep a note of any unrelated edits so they are not mixed into the migration.
3. Confirm the current Browser build works with **Ctrl+Shift+B**. Keep its successful output as the baseline.

## Phase 2: Confirm the SDK and platform setup

Run these from the repository root in the VS Code terminal:

```sh
"$HOME/.dotnet/dotnet" --list-sdks
"$HOME/.dotnet/dotnet" workload list
```

Confirm the .NET 10 SDK is listed. `wasm-tools-net8` was installed for the current .NET 8 Browser target; the .NET 10 Browser target uses the `wasm-tools` workload. Install workloads into this same `~/.dotnet` installation, one at a time:

```sh
"$HOME/.dotnet/dotnet" workload install wasm-tools
"$HOME/.dotnet/dotnet" workload install android
"$HOME/.dotnet/dotnet" workload install ios
```

The first workload is for WebAssembly; the latter two are for the mobile projects. If you are not ready to build Android or iOS, defer those two installs. Do not use `dotnet workload restore` on the whole solution as a substitute: that can provision workloads for every project. Do not add `sudo` if installation fails; keep the error output and investigate permissions for the user-owned SDK.

Check the installed workload list again:

```sh
"$HOME/.dotnet/dotnet" workload list
```

Workloads do not include every external platform prerequisite. Android builds may also require a configured Android SDK and Java installation. iOS builds require Xcode on macOS. Set those up only when testing their respective projects.

## Phase 3: Change the target frameworks

In VS Code, open each project file in the table above and change only its `TargetFramework` value to the corresponding .NET 10 target. Leave package references, app identifiers, and OS minimum-version properties unchanged for this first pass.

The Android project's `SupportedOSPlatformVersion` is currently `21.0`; the iOS project's is `13.0`. These express the oldest operating systems the app claims to support. Do not raise them just to silence a warning. If a .NET 10 or Avalonia diagnostic requires a higher minimum, stop and decide whether dropping older-device support is acceptable before changing it.

Also update hard-coded .NET 8 output paths if they are used by the developer workflow. In `.vscode/tasks.json`, the Debug and Release Browser server tasks refer to `net8.0-browser` publish directories; after retargeting, those paths should refer to `net10.0-browser`. The `Build .NET` task invokes the repository's `dk` script, which runs `dotnet build`, so keep its PATH pointed at `~/.dotnet` as in the working setup.

## Phase 4: Restore and build one project at a time

Run commands from the repository root, using the same `~/.dotnet` host. Restore and build in this order:

```sh
"$HOME/.dotnet/dotnet" restore "2026/ScoutApp/ScoutApp.csproj"
"$HOME/.dotnet/dotnet" build "2026/ScoutApp/ScoutApp.csproj" --configuration Release --no-restore

"$HOME/.dotnet/dotnet" restore "2026/ScoutApp.Desktop/ScoutApp.Desktop.csproj"
"$HOME/.dotnet/dotnet" build "2026/ScoutApp.Desktop/ScoutApp.Desktop.csproj" --configuration Release --no-restore

"$HOME/.dotnet/dotnet" restore "2026/ScoutApp.Browser/ScoutApp.Browser.csproj"
"$HOME/.dotnet/dotnet" build "2026/ScoutApp.Browser/ScoutApp.Browser.csproj" --configuration Release --no-restore
```

If those pass, test Android and iOS individually:

```sh
"$HOME/.dotnet/dotnet" restore "2026/ScoutApp.Android/ScoutApp.Android.csproj"
"$HOME/.dotnet/dotnet" build "2026/ScoutApp.Android/ScoutApp.Android.csproj" --configuration Release --no-restore

"$HOME/.dotnet/dotnet" restore "2026/ScoutApp.iOS/ScoutApp.iOS.csproj"
"$HOME/.dotnet/dotnet" build "2026/ScoutApp.iOS/ScoutApp.iOS.csproj" --configuration Release --no-restore
```

The solution file currently lists the common, Desktop, and Browser projects, but not the Android or iOS projects. Therefore, test Android and iOS directly as above; a successful solution build alone does not validate them.

If a project fails, note which command failed and preserve the first complete error. Distinguish package/target-framework errors from missing workloads or Android SDK, Java, and Xcode setup. Do not update all packages or change OS minimums in response to a generic failure.

## Phase 5: Verify the normal workflow

1. After the individual project builds pass, press **Ctrl+Shift+B** and confirm the Browser build succeeds using `~/.dotnet`.
2. Run the Debug/Release Browser server tasks if those are part of the normal workflow; confirm their publish paths point to `net10.0-browser`.
3. Check C# Doctor again. With all projects retargeted, it should no longer require the .NET 8 runtime for these projects. Confirm it selects the intended .NET 10 SDK.
4. Keep old SDK installations until the migrated projects and any other workspaces that use them have been checked. Installing .NET 10 does not require deleting .NET 8 or .NET 9.

## Current package inventory and caveats

Package versions are managed in `Directory.Packages.props`. Current direct versions include Avalonia `11.3.3`, CommunityToolkit.Mvvm `8.4.0`, QRCoder `1.6.0`, ReactiveUI `22.3.1`, and Xamarin.AndroidX.Core.SplashScreen `1.0.1.15`.

The `dotnet package list --include-transitive --no-restore` inventory succeeded for the common, Desktop, Browser, and Android projects. The iOS invocation returned `Sequence contains no matching element`; this output does not establish a package incompatibility. The actual .NET 10 restore/build is the compatibility test. If iOS package listing still fails after retargeting, retain that separate diagnostic while testing the project restore.

## References

- [Avalonia supported platforms](https://docs.avaloniaui.net/docs/supported-platforms)
- [Avalonia WebAssembly setup](https://docs.avaloniaui.net/docs/platform-specific-guides/webassembly)
- [Microsoft .NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy)

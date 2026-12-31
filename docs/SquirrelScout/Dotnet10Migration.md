# ScoutApp .NET 10 migration

This guide describes installing a .NET 10 toolchain and migrating the ScoutApp projects from .NET 8. Follow the two phases in order. If a command fails, save its complete output and stop at that step rather than applying unrelated fixes.

These instructions are for macOS. They have not been tested on Windows.

The paths below use `~/.dotnet` as an example, not a requirement. Choose an installation location that works for you. A path without spaces is recommended because the earlier WebAssembly compiler failure appeared to split a compiler path containing `Application Support`. Most importantly, install the .NET SDK and its workloads into the same .NET installation, and configure C# Dev Kit and build tasks to use that installation too.

## Phase 1: Install and prepare the .NET 10 toolchain

### 1. Choose where .NET 10 will live

Pick one .NET installation to use for this migration. For a user-owned installation, a path such as `~/.dotnet` or `~/Projects/dotnet10` avoids system-wide permissions. A system-wide location is also possible if you prefer it and can install workloads there.

Do not mix the SDK from one installation with workloads installed under another. For the examples in this guide, the selected installation is `~/.dotnet` and its host is `$HOME/.dotnet/dotnet`. If you choose another location, replace those paths consistently in every command and setting.

### 2. Install the .NET 10 SDK

For a user-owned install at `~/.dotnet`, download Microsoft's official [`dotnet-install.sh`](https://learn.microsoft.com/dotnet/core/tools/dotnet-install-script) script and run it with an explicit install directory. For example, if the script is in the current directory:

```sh
bash ./dotnet-install.sh --version 10.0.405 --install-dir "$HOME/.dotnet"
```

This adds the SDK to that location without replacing SDKs installed elsewhere. Alternatively, use Microsoft's macOS `.pkg` installer for a system-wide installation; if you choose that route, use its installation path consistently for the remaining setup.

### 3. Install the WebAssembly workload into that same installation

For the example user-local installation:

```sh
"$HOME/.dotnet/dotnet" workload install wasm-tools
```

The .NET 10 Browser target uses `wasm-tools`. `wasm-tools-net8` was used for the previous .NET 8 Browser target and is not a substitute for the .NET 10 workload. Always invoke `workload install` using the `dotnet` host inside the SDK installation you chose.

Verify the SDK and workload using that same host:

```sh
"$HOME/.dotnet/dotnet" --list-sdks
"$HOME/.dotnet/dotnet" workload list
```

The SDK should be .NET 10, and the workload list should include `wasm-tools`.

### 4. Configure VS Code and build tasks to use the chosen installation

Set the VS Code user setting `dotnet.projectSdkPath` to the full path of the chosen `dotnet` executable. For the example:

```json
"dotnet.projectSdkPath": "/Users/your-user/.dotnet/dotnet"
```

Replace `/Users/your-user` with your macOS home path. This setting controls C# Dev Kit's SDK selection; it does not automatically change every task's `PATH`.

The repository's **Build .NET** task launches `./dk`, which invokes `dotnet build` by finding `dotnet` on `PATH`. Make sure that task's macOS `PATH` puts the chosen installation directory first. For the example installation, that directory is `$HOME/.dotnet`. The task should continue to preserve its existing `DK_FACADE` environment setting. Check the output from C# Doctor and a task build to confirm they are using the same .NET installation.

After changing process environment or SDK selection, fully quit and relaunch VS Code; Reload Window alone does not refresh the process environment.

### 5. Set up optional mobile tooling only when needed

Android builds require the .NET `android` workload plus Android SDK and Java tooling. iOS builds require the .NET `ios` workload and Apple's Xcode tooling on macOS. Install these into the same .NET installation only when you are ready to build those platforms. They are not prerequisites for migrating and building Browser/Desktop.

Avoid running `dotnet workload restore` on the entire solution if you only want Browser/Desktop, since it can request workloads for all included projects. Install only the workload for the platform you intend to work on.

### 6. Preserve a working baseline and review package versions

Before changing project files, work on the `Dotnet10-Migration` branch, review its changes, and keep a record of the currently successful Browser/Desktop build. Package versions are centrally managed in `Directory.Packages.props`; Avalonia packages are pinned together at `11.3.3`. Keep package versions unchanged for the first migration attempt. Change an individual package only when restore/build identifies a concrete incompatibility.

## Phase 2: Migrate the app and verify it

### 1. Change target frameworks for projects in scope

Change each project's `TargetFramework` to its .NET 10 equivalent:

| Project | Current target | .NET 10 target |
| --- | --- | --- |
| `2026/ScoutApp/ScoutApp.csproj` | `net8.0` | `net10.0` |
| `2026/ScoutApp.Desktop/ScoutApp.Desktop.csproj` | `net8.0` | `net10.0` |
| `2026/ScoutApp.Browser/ScoutApp.Browser.csproj` | `net8.0-browser` | `net10.0-browser` |
| `2026/ScoutApp.Android/ScoutApp.Android.csproj` | `net8.0-android` | `net10.0-android` |
| `2026/ScoutApp.iOS/ScoutApp.iOS.csproj` | `net8.0-ios` | `net10.0-ios` |

The shared `ScoutApp` project is referenced by each platform project, so its target must be compatible with the platform projects you intend to build. Browser and Desktop have already been migrated and tested in this workspace. Android is a possible later migration target; iOS may remain deferred, but if its project stays on .NET 8 while referencing the .NET 10 shared project, it is not verified and may not build.

For a Browser/Desktop-only migration, the Android and iOS targets can be left unchanged temporarily, but record them as deferred/unverified. Do not assume the entire solution or every platform has migrated successfully.

### 2. Update framework-specific task paths

Do not rename generated `bin` or `obj` folders manually. .NET creates new output folders when a project is built for its new target framework.

The Debug and Release Browser server tasks in `.vscode/tasks.json` contain hard-coded `net8.0-browser` publish paths. If using those tasks after migrating Browser, change those paths to `net10.0-browser`.

Keep the Build .NET task's `PATH` pointed at the same installation used in Phase 1. This is necessary because `./dk` invokes `dotnet build` through `PATH`.

### 3. Restore and build projects individually

Run commands from the repository root, using the same .NET host selected in Phase 1. For the example `~/.dotnet` installation, begin with the shared, Desktop, and Browser projects:

```sh
"$HOME/.dotnet/dotnet" restore "2026/ScoutApp/ScoutApp.csproj"
"$HOME/.dotnet/dotnet" build "2026/ScoutApp/ScoutApp.csproj" --configuration Release --no-restore

"$HOME/.dotnet/dotnet" restore "2026/ScoutApp.Desktop/ScoutApp.Desktop.csproj"
"$HOME/.dotnet/dotnet" build "2026/ScoutApp.Desktop/ScoutApp.Desktop.csproj" --configuration Release --no-restore

"$HOME/.dotnet/dotnet" restore "2026/ScoutApp.Browser/ScoutApp.Browser.csproj"
"$HOME/.dotnet/dotnet" build "2026/ScoutApp.Browser/ScoutApp.Browser.csproj" --configuration Release --no-restore
```

If and when Android is in scope and its workload and platform tools are ready, restore/build it directly:

```sh
"$HOME/.dotnet/dotnet" restore "2026/ScoutApp.Android/ScoutApp.Android.csproj"
"$HOME/.dotnet/dotnet" build "2026/ScoutApp.Android/ScoutApp.Android.csproj" --configuration Debug --no-restore
```

Test iOS separately only if it is in scope and Xcode/tooling are ready:

```sh
"$HOME/.dotnet/dotnet" restore "2026/ScoutApp.iOS/ScoutApp.iOS.csproj"
"$HOME/.dotnet/dotnet" build "2026/ScoutApp.iOS/ScoutApp.iOS.csproj" --configuration Debug --no-restore
```

The solution file currently includes the shared, Desktop, and Browser projects, but not Android or iOS. A solution build therefore does not validate those mobile projects; use the direct project commands when testing them.

If a command fails, save the complete output and identify which project and command failed. A package/target-framework error is different from a missing workload or a missing Android SDK, Java, or Xcode prerequisite. Fix the first concrete failure before continuing; do not upgrade all packages or change OS minimums in response to a generic error.

The Android project currently declares `SupportedOSPlatformVersion` 21 and the iOS project declares 13. These indicate minimum operating system versions supported by the app. Do not raise them simply to silence a diagnostic; first decide whether dropping older device support is acceptable.

### 4. Verify normal use and record what remains

1. Press **Ctrl+Shift+B** and confirm the Browser build succeeds using the chosen .NET 10 installation.
2. Run the Browser and Desktop apps you rely on. If using the Browser server tasks, confirm their paths point to the `net10.0-browser` output.
3. Check C# Doctor and confirm its selected SDK is the chosen .NET 10 installation.
4. Mark Android and iOS as unverified unless you separately built and tested them with their required workloads and platform tools.
5. Keep other SDK installations and older generated outputs until you have confirmed no other project or workflow depends on them. .NET SDKs can coexist; deleting older installations is not part of this migration.

## Package inventory and known caveats

Current central package versions include Avalonia `11.3.3`, CommunityToolkit.Mvvm `8.4.0`, QRCoder `1.6.0`, ReactiveUI `22.3.1`, and Xamarin.AndroidX.Core.SplashScreen `1.0.1.15`.

The `dotnet package list --include-transitive --no-restore` inventory succeeded for the shared, Desktop, Browser, and Android projects. The iOS invocation returned `Sequence contains no matching element`; this output alone does not establish a package incompatibility. The actual restore/build after retargeting is the compatibility test.

## References

- [Avalonia supported platforms](https://docs.avaloniaui.net/docs/supported-platforms)
- [Avalonia WebAssembly setup](https://docs.avaloniaui.net/docs/platform-specific-guides/webassembly)
- [Avalonia Android setup](https://docs.avaloniaui.net/docs/platform-specific-guides/android)
- [Microsoft .NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy)
- [Microsoft `dotnet-install` script](https://learn.microsoft.com/dotnet/core/tools/dotnet-install-script)

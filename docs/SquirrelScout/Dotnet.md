This file is notes and instructions on how to correctly install the right .NET after some weird C# Dev Kit problems I've been having for some time. NOTE: These problems occur only if the .NET is trying to be installed on a user-wide level, and these problems should be resolved if you install the required .NET or later on a system-wide level and change the user preference to a shared directory with other SDKs.

# .NET and C# Dev Kit troubleshooting

## Workload errors during restore

### `NETSDK1147`: required workloads are missing

**Why:** A restore or build of a platform project needs a workload that is not installed for the SDK installation being used. Workloads are associated with a particular .NET installation/SDK band; seeing `wasm-tools-net8` under `/usr/local/share/dotnet/dotnet` and SDK 9.0.300 did not mean it was available to C# Dev Kit's selected SDK 10.0.405 under `~/Library/Application Support/dotnetup/dotnet`.

The logged solution restore reported:

- `ScoutApp.Browser`: `wasm-tools-net8`
- `ScoutApp.Android`: `android` and `wasm-tools-net8`
- `ScoutApp.iOS`: `ios` and `wasm-tools-net8`

**Fix:** Check which host C# Dev Kit selected in C# Doctor, then list workloads for that exact host:

```sh
"/Users/Caleb/Library/Application Support/dotnetup/dotnet/dotnet" workload list
```

Install only the workload needed for a project you intend to build, using that same host. For example, the Browser project needs `wasm-tools-net8`. A solution-wide `dotnet workload restore` can also request Android and iOS workloads because those projects are in the solution; if those platforms are not needed, restore/build the Browser project alone. A missing workload blocks that project; it does not show that the project is otherwise unusable.

## `ProjectDataBuild` package-reference mismatch

**Why:** C# Dev Kit found that the current `Avalonia.Diagnostics` package-reference settings did not match those recorded in the restore assets. In `ScoutApp.csproj`, `IncludeAssets` and `PrivateAssets` change based on `Configuration`, so a restore made with different configuration settings can leave an assets graph that does not match the current evaluation.

**Fix:** Restore with the same configuration used to evaluate/build the project, then let C# Dev Kit refresh ProjectData. Check `obj/project.assets.json` only if the mismatch persists; do not edit package settings just to silence the diagnostic. The log captured this as a ProjectData refresh failure after the workload-blocked restore, not as a compiler error.

## Build task error `MSB4062`

The error reported that C# Dev Kit's `Microsoft.NET.ProjectData.Tasks.GetProjectDataCachePathTask` could not load `System.Runtime, Version=10.0.0.0`.

**Why:** The ProjectData MSBuild task could not load the .NET 10 runtime assembly it depends on. The exact cause is not confirmed by the available output; a mismatch between the SDK/MSBuild host running the task and the runtime expected by the installed C# Dev Kit task is a likely explanation.

**Fix:** First confirm C# Dev Kit selects the intended .NET 10 SDK in C# Doctor, and that the terminal uses the same installation (`dotnet --info`). Remove a temporary `dotnet.projectSdkPath` override if it points to another SDK, then fully quit and relaunch VS Code after changing the process environment. Retry the normal build task. If it still fails, retain the task output and investigate the SDK/MSBuild host pairing rather than changing project target frameworks.

As a temporary workaround, passing `-p:EnableProjectDataOnBuild=false` bypasses the ProjectData build task, which is why it allowed compilation to proceed. It does not repair the task-loading problem and disables that ProjectData-on-build step for that invocation.

## Browser build error: Emscripten cannot find `clang-16`

The Browser build reached the .NET 8 WebAssembly native compilation step, then failed compiling `corebindings.c`, `driver.c`, and `pinvoke.c`. The Emscripten `clang` wrapper reported that it could not find `clang-16`; its path was split at the space in `Library/Application Support`. The `USE_WEBGL2` and `MAX_WEBGL_VERSION` linker-setting warnings in the output are not the fatal error.

**Why:** The selected .NET installation is under a path containing spaces, and the Emscripten wrapper appears to use its compiler path without preserving that path as one argument. The build output strongly suggests a quoting/path-with-spaces problem, though it does not prove which script or component introduced it.

**Fix:** The robust workaround is to use a .NET SDK installation rooted in a path with no spaces, with SDK 10.0.400 or later and the required `wasm-tools-net8` workload installed into that same installation. Point C# Dev Kit to that host, restart VS Code if its process environment or SDK selection changed, and confirm the selected SDK in C# Doctor before rebuilding. Do not switch back to the existing `/usr/local/share/dotnet/dotnet` installation unless it has a qualifying SDK: the reported installation had SDK 9.0.300 and does not meet this workspace's SDK 10 minimum. A symlink to the current installation may not help if the compiler wrapper contains the original absolute path.

## C# Doctor reports a missing .NET 8 runtime

The projects target .NET 8, while the selected `~/.dotnet` installation has the .NET 10 SDK and `wasm-tools-net8` workload but no .NET 8 runtime. C# Doctor may report that runtime requirement as unavailable.

**Why:** An SDK, a workload, and a runtime are separate components. The .NET 10 SDK can build a `net8.0` project when its required targeting/build packs are available, but running a `net8.0` application requires a compatible .NET 8 runtime.

**Fix:** No action is needed if the goal is only to build the Browser project and it already succeeds; this warning does not undo the SDK/workload setup. Install the .NET 8 runtime into the selected installation only if you need to run .NET 8 applications locally or want C# Doctor's runtime requirement satisfied. The runtime is optional for the current build workflow.

## SDK selection notes

C# Dev Kit's selected SDK is authoritative for its project operations. Check the selected host and SDK in C# Doctor rather than assuming the first `dotnet` on a terminal's `PATH` is the one C# Dev Kit uses. The .NET 9 installation at `/usr/local/share/dotnet/dotnet` had `wasm-tools-net8` for SDK 9.0.300, but C# Dev Kit requires at least SDK 10.0.400 in this workspace; pointing it at SDK 9 caused a Doctor requirement warning even though the Browser project built.

Do not downgrade the SDK or C# Dev Kit just to work around a missing workload or a ProjectData task error. Keep the SDK requirement satisfied, install needed workloads into the selected installation, and use project-specific restore/build commands when unrelated platform workloads are not needed.

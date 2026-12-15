# Building from source

You do not need to build anything to use TPGC: the installer on the [releases page](https://github.com/BigShoots/TPGC/releases) has everything. This page is for developers who want to build the app, run its tests or make an installer.

## What is in the repository

TPGC is a C# application on .NET 10 with an Avalonia interface. The meter tools and the built-in pattern generator are separate native programs that the app starts as it needs them.

| Folder | Contents |
| --- | --- |
| `src/Tpgc.Core` | Shared contracts, colour science, patch sets, sessions and settings. |
| `src/Tpgc.PatchGenerator` | Runs the built-in patch generator program and sends it patches. |
| `src/Tpgc.Generators` | Network generators: PGenerator and madTPG. |
| `src/Tpgc.Meters` | The ArgyllCMS `spotread` driver, meter detection, meter profiles and the simulated meter. |
| `src/Tpgc.Lg` | The LG webOS client: pairing, picture settings, calibration uploads and the TV's internal pattern generator. |
| `src/Tpgc.Calibration` | The measurement runner, Auto Cal, 3D LUT and ICC profile building, and reports. |
| `src/Tpgc.App` | The Avalonia application. |
| `tests/` | xUnit test projects, with fake devices in place of meters, TVs and generators. |
| `tools/` | A developer command line, a UI automation script and the script that makes the picture mode clips. |
| `native/` | Build scripts for ArgyllCMS and the patch generator. |
| `installer/` | The Windows installer script and the packaging scripts. |

There are two solution files. `TPGC.sln` holds the app and its libraries. `TPGC.Development.sln` adds the test projects and `tools/Tpgc.DevCli`.

## Prerequisites

- The .NET 10 SDK.
- For meters and profile building: a folder with the ArgyllCMS tools (see [Native tools](#native-tools)). Without it the app still runs and the simulated meter works.
- For the built-in pattern generator and Install & Apply: the patch generator and ICC Profile Loader programs.
- For the Windows installer: NSIS (`makensis.exe`), on Windows or inside WSL.

## Build output and TPGC_BUILD_ROOT

`Directory.Build.props` moves all build output out of the source tree, so the sources can sit on a network share while the build runs on a local disk.

- If the `TPGC_BUILD_ROOT` environment variable is set, output goes there.
- Otherwise, on Windows, output goes to `%LOCALAPPDATA%\TPGC-dev\build`.

Under that root each project gets `obj\<project>\` and `bin\<project>\`. A debug build of the app therefore lands in `bin\Tpgc.App\Debug\net10.0\`.

The same file holds the app version in its `<Version>` element. The installer scripts read the version from there.

## Building and running

From the repository root:

```sh
dotnet build TPGC.sln
```

Start the app from its project:

```sh
dotnet run --project src/Tpgc.App
```

Build and run the tests with the development solution:

```sh
dotnet test TPGC.Development.sln
```

The tests need no meter, TV or generator.

### Environment variables

A development build looks for its native tools and data in these places:

| Variable | Purpose | If not set |
| --- | --- | --- |
| `TPGC_ARGYLL_DIR` | Folder with the ArgyllCMS tools (`spotread` and the others), or a folder with them in `bin`. | An `argyll` folder next to the app, then `%LOCALAPPDATA%\TPGC-dev\argyll`. |
| `TPGC_PATCHGEN_DIR` | Folder with the patch generator and ICC Profile Loader. | A `patchgen` folder next to the app, then `%LOCALAPPDATA%\TPGC-dev\patchgen`. |
| `TPGC_DATA_DIR` | Data folder for settings, sessions and profiles. Use it to keep a test run away from your real data. | `%LOCALAPPDATA%\TPGC`. |
| `TPGC_NO_UPDATE_CHECK` | Set to `1` to skip the update check at startup. | The check follows the setting in the update window. |

## Native tools

### ArgyllCMS

TPGC uses a fork of ArgyllCMS, [BigShoots/ArgyllCMS_ICC4.4](https://github.com/BigShoots/ArgyllCMS_ICC4.4) (branch `feature/icc44-cicp`). The script cross-builds it for Windows x64 on Debian or Ubuntu, for example inside WSL:

```sh
native/argyll/build-windows.sh [work dir] [output dir]
```

The defaults are `/root/argyll-win` and its `out` subfolder. The script installs `jam` and the MinGW-w64 compiler with `apt-get` if they are missing, checks out a pinned commit (override it with `ARGYLL_COMMIT`), and builds `spotread`, `ccxxmake`, `oeminst`, `chartread`, `applycal`, `colprof`, `profcheck` and `targen`. Copy the output to `%LOCALAPPDATA%\TPGC-dev\argyll`, or point `TPGC_ARGYLL_DIR` at it.

`native/argyll/build-linux.sh` builds the same tools natively for Linux x64, with the same arguments.

### Patch generator and ICC Profile Loader

The built-in pattern generator and the ICC Profile Loader are built from the ICC Tools sources ([BigShoots/Pgenerator_Plus_ICC_Tools](https://github.com/BigShoots/Pgenerator_Plus_ICC_Tools)) with TPGC's own name, icon and two patches from `native/patchgen`. The script needs the MinGW-w64 compiler, `git` and an SDL3 MinGW x64 development folder:

```sh
native/patchgen/build-windows.sh <ICC Tools source> <SDL3 MinGW x64 directory> <output directory>
```

It writes `PGeneratorPlusPatchCompanion.exe`, `PGenProfileLoader.exe` and `SDL3.dll` to the output directory. Put them in `%LOCALAPPDATA%\TPGC-dev\patchgen`, or point `TPGC_PATCHGEN_DIR` at the folder.

`native/patchgen/build-sdl3-linux.sh` builds `libSDL3.so.0` for the Linux package.

## Building the Windows installer

`installer/build-windows.ps1` publishes a self-contained win-x64 build of the app, adds the native tools and compiles `installer/TPGC.nsi` with NSIS.

```powershell
.\installer\build-windows.ps1
```

| Parameter | Default | Meaning |
| --- | --- | --- |
| `-ArgyllRuntime` | `%LOCALAPPDATA%\TPGC-dev\argyll` | Folder with the ArgyllCMS tools to bundle. It must contain `spotread.exe` and `ccxxmake.exe`. |
| `-PatchGeneratorRuntime` | `bin\Tpgc.App\Release\net10.0\patchgen` under the build root | Folder with `PGeneratorPlusPatchCompanion.exe`, `PGenProfileLoader.exe` and `SDL3.dll`. |
| `-ArgyllArchive` | downloaded | The official ArgyllCMS 3.5.0 Windows x64 zip. The script downloads it if you do not pass one, and refuses an archive whose SHA-256 does not match. |
| `-OutputPath` | `installer\TPGC-Setup-x64.exe` under the build root | Where the setup program is written. |
| `-WslMakensis`, `-WslNsisPath` | none | Use `makensis` inside WSL when NSIS is not installed on Windows. |

The official ArgyllCMS archive supplies the USB driver installer and the licence file. The script stops if Windows does not validate the signature on the USB driver.

The installer puts TPGC in `%LOCALAPPDATA%\Programs\TPGC` for the current user and needs no administrator rights, except for the optional Argyll USB driver step.

### Releases and the updater

The in-app updater reads the latest full release of `BigShoots/TPGC` on GitHub. For **Download and Install** to work, a release needs:

- a tag with a version number such as `v1.2.3`, higher than the installed version;
- an installer asset whose name starts with `TPGC-` and ends with `-Setup-x64.exe` (the build script's `TPGC-Setup-x64.exe` qualifies);
- a `SHA256SUMS` file with an entry for that installer.

Drafts and pre-releases are ignored.

## Other packages

Two more scripts in `installer/` make packages for other systems. Both run from PowerShell on Windows, use WSL, and download the patch generator from an ICC Tools release with the GitHub CLI (`gh`).

- `build-macos.ps1` makes `TPGC-<version>-macOS-arm64-TEST.zip`, a test package for Apple Silicon. It is ad-hoc signed and not notarized, so macOS asks the user to allow it once.
- `build-linux.ps1` makes `TPGC-<version>-linux-x64.tar.gz`, which contains `install.sh` and `uninstall.sh` for a per-user install.

## Developer tools

| Tool | Use |
| --- | --- |
| `tools/Tpgc.DevCli` | A command line that exercises parts of TPGC without the interface: `discover`, `pgenerator <address>` and `patches <patch generator exe> ...`. Run it without arguments for the usage. |
| `tools/ui/Drive-App.ps1` | Drives the TPGC window through UI Automation (press buttons, select tabs, open menus, save pictures of the window) for a development check. The step list is in the comment at the top of the script. |
| `tools/mode-clips/build-mode-clips.ps1` | Builds the picture mode clips in `src/Tpgc.App/ModeClips`. It needs ffmpeg 7.1 or later with libx264 and libx265, and dovi_tool 2.x. See [Picture mode clips](Picture-Mode-Clips). |

Example for the picture mode clips:

```powershell
.\tools\mode-clips\build-mode-clips.ps1 -Ffmpeg C:\ffmpeg\bin\ffmpeg.exe -DoviTool C:\tools\dovi_tool.exe
```

# Preferences and updates

This page covers the **Preferences** window, where TPGC keeps your data, how to back that data up or move it to another computer, and how to update the app.

## Preferences

Open **Options > Preferences...** (Ctrl+,). Changes are saved as you make them.

![Preferences window](images/preferences.png)

### Files

| Row | What it shows |
| --- | --- |
| **Your data** | The folder that holds your settings, sessions and other files. **Open folder** opens it in the file manager. |
| **Patch generator** | The folder of the built-in pattern generator program. |
| **ArgyllCMS tools** | The folder of the ArgyllCMS tools TPGC uses for meters and profiles. |

If the last two rows say **Missing from this installation**, the built-in generator or the meters cannot work. Reinstall TPGC. See [Installation](Installation).

### Interface

| Setting | Choices | Effect |
| --- | --- | --- |
| **Zoom** | 75%, 80%, 90%, 100%, 110%, 125% | Scales every window. The default is 100%. |
| **Chart focus** | **On** or off | When you select a patch by hand, the Calibration charts dim the other steps. It does not apply during a run. On by default. |
| **Theme** | Dark, Light | The colours of every window and chart. The default is Dark. |

### About

The last card shows the installed version and the licences of the bundled tools: ArgyllCMS (AGPL version 3) for meter access and SDL3 (zlib licence) for the patch generator. **Help > About TPGC** shows the version as well.

## Your data folder

On Windows your data is in `%LOCALAPPDATA%\TPGC`. **File > Open Data Folder** opens it, as does **Open folder** in Preferences. It is separate from the program folder, so updating or reinstalling TPGC leaves it alone.

| Item | Contents |
| --- | --- |
| `settings.json` | The app settings: generator, meter, targets, measurement options and interface choices. |
| `sessions` | Saved calibration sessions. See [Sessions and reports](Sessions-and-Reports). |
| `icc-profiles` | Profiles made on the Display Profiling tab, with their readings and checks. |
| `luts` | The 3D LUT library. |
| `corrections` | Meter profiles you created or imported. |
| `patterns` | Patterns you added on the Patterns tab. |
| `lg` | Pairing keys for LG TVs. |
| `backups` | Safety copies made by an import. |

## Backing up and moving your data

### Export

1. Choose **File > Export Settings and Data...**.
2. Pick where to save the file. The suggested name is `tpgc-` followed by the date, with the extension `.tpgcbackup`.
3. A message confirms how many files were exported.

The backup holds the settings, sessions, custom series, meter and ICC profiles, and LUTs. TV pairing keys are never included, so a TV has to be paired again on another computer.

### Import

1. Choose **File > Import Settings and Data...** and select a `.tpgcbackup` file.
2. Confirm with **Import**.
3. Restart TPGC to load the imported settings.

An import replaces the files the backup contains and leaves everything else in the data folder as it is. Before anything is replaced, the old copies are saved to a `before-import-` zip in the `backups` folder of the data folder, so you can put them back by hand. A backup made by a newer TPGC is refused; update TPGC first.

## Diagnostic bundle

**File > Save Diagnostic Bundle...** writes a zip for a bug report. It contains information about the system (TPGC version, operating system, architecture), the settings files from the top of the data folder, and any log files. It holds no TV pairing keys, sessions or profiles. See [Troubleshooting](Troubleshooting#reporting-a-problem).

## Updates

TPGC updates itself from the releases published on GitHub. Only full releases are offered; pre-releases are ignored.

### Checking when TPGC starts

Each time it starts, TPGC asks GitHub for the latest release. If a newer one exists, a notice appears: "TPGC x.y.z is available. Choose Help > Check for Updates to install it." Nothing is downloaded or installed until you ask. Without a network connection the check is skipped silently.

### Installing an update

1. Choose **Help > Check for Updates...**.
2. The window shows the **Installed version**, the **Latest release** and its **Release notes**.
3. If a newer version is available, click **Download and Install**.
4. TPGC downloads the installer and checks it against the checksum published with the release. Then it closes, installs the update and starts again.

![Check for Updates window](images/check-for-updates.png)

Your settings and sessions are kept. The update installs silently and skips the Argyll USB driver step; run **Install Argyll USB Drivers** from the TPGC folder in the Start menu if you need the drivers later.

If a calibration is running when the download finishes, TPGC does not close. Finish or stop the calibration, then press **Download and Install** again.

| Control | What it does |
| --- | --- |
| **Check for updates when TPGC starts** | Turns the check at startup on or off. On by default. |
| **Releases page** | Opens the TPGC releases on GitHub in your browser. |
| **Check again** | Repeats the check. |
| **Download and Install** | Available when a newer release has an installer for this system. |
| **Close** | Closes the window. A check or download in progress is stopped. |

### When an update does not install

| Message | What to do |
| --- | --- |
| "Couldn't reach GitHub to check for updates. Check the internet connection." | Check the connection and press **Check again**. |
| "GitHub did not answer in time. Try again later." | Wait and press **Check again**. |
| "There is no installer for this system in the release; download it from the releases page." | Click **Releases page** and download the package by hand. This is what the macOS test builds show. |
| "The downloaded ... does not match its published checksum, so it was deleted and nothing was installed." | The download was damaged. Press **Download and Install** again. |
| "... has no SHA256SUMS file, so the download can't be checked. Nothing was installed." | Download the installer from the **Releases page** instead. |

You can always update by downloading the latest installer from the [releases page](https://github.com/BigShoots/TPGC/releases) and running it over the existing installation.

## Supporting the project

TPGC is free to use, including AutoCal. **Help > Buy me a coffee** opens a page where you can support its development.

# Installation

This page covers downloading and installing TPGC, what the installer puts on your computer, the Argyll USB driver option, and where TPGC keeps your data.

## Download

From the [latest release](https://github.com/BigShoots/TPGC/releases/latest), download:

- `TPGC-X.Y.Z-Setup-x64.exe`, the Windows installer
- `SHA256SUMS`, to check the download (optional)

The installer needs 64-bit (x64) Windows. It stops with a message on anything else.

## Install on Windows

1. Run `TPGC-X.Y.Z-Setup-x64.exe`. TPGC installs for the current Windows user, so the installer itself does not ask for administrator rights.
2. On the components page, choose what to install:

   | Component | What it does |
   | --- | --- |
   | **TPGC** | The application and its calibration tools. Always installed. |
   | **TPGC Companion** | Adds **TPGC Companion** to the Start menu, so this computer can show the patches of TPGC running on another computer. See [Companion and ICC Profile Loader](Companion-and-ICC-Profile-Loader). |
   | **Argyll USB instrument drivers** | Runs the ArgyllCMS USB driver setup at the end of the installation. See below. |

3. Let the installation finish, then start **TPGC** from the Start menu.

TPGC is installed in `%LOCALAPPDATA%\Programs\TPGC`. To remove it, uninstall **TPGC** from the Windows list of installed apps. Your data folder is left in place.

### What the installer includes

You do not need to install anything else to measure a display:

- the TPGC application,
- the TPGC Pattern Generator, which shows patches on a display connected to this computer,
- the TPGC ICC Profile Loader, which installs and applies display profiles,
- the ArgyllCMS tools that TPGC uses to talk to meters.

The installer adds these entries to the **TPGC** folder of the Start menu:

| Start menu entry | Opens |
| --- | --- |
| **TPGC** | The application. |
| **TPGC Companion** | TPGC in Companion mode (only if you ticked that component). |
| **TPGC Pattern Generator** | The patch window program. TPGC starts it for you when you press **Start** in the Pattern Generator window. |
| **TPGC ICC Profile Loader** | The profile loader. |
| **Install Argyll USB Drivers** | The ArgyllCMS USB driver setup. |

### The Argyll USB driver option

Some meters need the ArgyllCMS USB driver before TPGC can see them. The EFI ES-2000 and the i1Pro 2 are examples. USB HID meters such as the i1Display Pro already work with the driver built into Windows and do not need it.

Leave **Argyll USB instrument drivers** ticked if your meter needs the driver. When the installation reaches that step, Windows asks for administrator approval and the ArgyllCMS driver setup opens. After it finishes, unplug the meter, plug it back in, and look for meters again in TPGC.

If you cancel the driver setup, or find later that you need it, run **Install Argyll USB Drivers** from the **TPGC** folder of the Start menu.

## First start

TPGC opens on the **Calibration** tab. To take a first reading:

1. Open **Devices > Pattern Generator...**, choose where the patches should appear, and press **Start**. See [Pattern generators](Pattern-Generators).
2. On the **Calibration** tab, select and connect your meter. If no meter is found, **Use simulated meter** lets you try the interface without hardware.
3. Choose the signal and targets, then read a patch or run a series. See [Measuring with a meter](Measuring-with-a-Meter).

For a walk round the window, see the [Interface tour](Interface-Tour).

## Your data folder

TPGC keeps everything you create in one per-user folder: settings, sessions, custom series, meter profiles, ICC profiles, LUTs, calibration history and the images and videos you add as patterns.

| System | Folder |
| --- | --- |
| Windows | `%LOCALAPPDATA%\TPGC` |
| Linux | `~/.local/share/TPGC` |

**File > Open Data Folder** opens it in your file manager. The same path is shown in **Options > Preferences...**.

To move your work to another computer, or to keep a copy:

- **File > Export Settings and Data...** writes the data folder to one `.tpgcbackup` file. TV pairing keys are not included, so a TV has to be paired again on another computer.
- **File > Import Settings and Data...** restores a backup. It replaces the settings, sessions, series, profiles and LUTs the backup contains. The files it replaces are kept in the `backups` folder of the data folder. Restart TPGC after the import.

## Updating

When TPGC starts, it checks for a newer release and shows a notification if there is one. **Help > Check for Updates...** runs the check by hand and can download and install the new version. Your settings and data are kept. See [Preferences and updates](Preferences-and-Updates).

## Linux

The release also has `TPGC-X.Y.Z-linux-x64.tar.gz` for 64-bit Linux.

1. Unpack the archive and run `./install.sh` from the unpacked folder.
2. The script installs TPGC for the current user in `~/.local/opt/TPGC`, adds a `tpgc` command in `~/.local/bin`, and adds **TPGC** and **TPGC Companion** to the application menu.
3. Meters are USB devices that only root may open until an ArgyllCMS access rule is installed. The script installs it as `/etc/udev/rules.d/55-Argyll.rules` and asks for your `sudo` password for that step only. Unplug and reconnect the meter once afterwards.

To remove TPGC, run `~/.local/opt/TPGC/uninstall.sh`. Your settings and sessions in `~/.local/share/TPGC` are kept.

## macOS

macOS builds are test versions for Apple Silicon and are published separately from the main release. They are not notarised by Apple, so macOS asks you to allow the app once. TPGC cannot install updates by itself on macOS: download the new version from the releases page.

If you would rather compile TPGC yourself, see [Building from source](Building-from-Source).

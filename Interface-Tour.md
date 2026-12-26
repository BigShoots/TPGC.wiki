# Interface tour

This page shows where things are in TPGC: the menus, the section tabs, the windows that open from the menus, the status bar and the Live Information panel.

![The TPGC main window](images/calibration-greyscale.png)

## Layout

The main window has four parts, from top to bottom:

- the **menu bar**: File, View, Devices, Options and Help,
- the **section tabs**: Calibration, 3D LUT, Display Profiling, Meter Profiling and Patterns, plus Automation while an LG TV is connected,
- the section itself, which fills the window,
- the **status bar**, with the pattern generator, meter and TV in use.

The work you do with a meter lives on the section tabs. Devices and settings open in their own windows from the menus, so you can keep one beside the section you are working in.

## Section tabs

| Tab | What it is for |
| --- | --- |
| **Calibration** | Connect the meter, set targets, read patches and series, view the charts, and run LG Auto Cal. See [Measuring with a meter](Measuring-with-a-Meter), [Calibration settings](Calibration-Settings) and [Calibrating colour](Calibrating-Colour). |
| **3D LUT** | Measure a display, build a 3D LUT, view it and export it. See [3D LUT](3D-LUT). |
| **Display Profiling** | Create an ICC profile for a computer display and apply it. See [Display profiling](Display-Profiling). |
| **Meter Profiling** | Import, create and manage meter corrections (CCSS and CCMX). See [Meter profiles](Meter-Profiles). |
| **Patterns** | Test images and videos for setting basic picture controls by eye. See [Diagnostic patterns](Diagnostic-Patterns). |
| **Automation** | Run several LG calibrations unattended. Shown while an LG TV is connected. See [Automation](Automation). |

**Ctrl+1** to **Ctrl+6** switch between the tabs in that order.

## Menus

### File

| Item | What it does |
| --- | --- |
| **Sessions...** (Ctrl+O) | Opens the Sessions window. See [Sessions and reports](Sessions-and-Reports). |
| **Open Data Folder** | Opens the folder where TPGC keeps your settings and data. |
| **Export Settings and Data...** | Saves your settings and data as one `.tpgcbackup` file. |
| **Import Settings and Data...** | Restores a backup. Restart TPGC afterwards. |
| **Save Diagnostic Bundle...** | Saves a zip with system information, settings and logs for a bug report. It contains no TV keys, sessions or profiles. |
| **Exit** (Alt+F4) | Closes TPGC. |

See [Installation](Installation#your-data-folder) for more on the data folder and backups.

### View

**Calibration**, **3D LUT**, **Display Profiling**, **Meter Profiling**, **Diagnostic Patterns** and **Automation** switch to that section tab. **Live Information** (F9) shows or hides the panel on the right. **Full Screen** (F11) hides the window frame and taskbar; press F11 again to go back.

### Devices

| Item | Opens |
| --- | --- |
| **Pattern Generator...** (Ctrl+G) | Where you choose and start the pattern generator. See [Pattern generators](Pattern-Generators). |
| **Output Signal...** | The HDMI signal of a PGenerator. See [Output signal](Output-Signal). |
| **LG TV...** | Pairing with an LG TV and its picture controls. See [LG TV control](LG-TV-Control). |

### Options

| Item | Opens |
| --- | --- |
| **Measurement Options...** | Patch size, delays and the other options used by every measurement. See [Measuring with a meter](Measuring-with-a-Meter). |
| **Preferences...** (Ctrl+,) | Zoom, theme, chart focus, and where your files are. See [Preferences and updates](Preferences-and-Updates). |

### Help

**Check for Updates...** looks for a newer release. **About TPGC** shows the installed version. **Buy me a coffee** opens the project's support page in your browser.

## Device and settings windows

Pattern Generator, Output Signal, LG TV, Sessions, Measurement Options and Preferences each open in a separate window. A window stays open while you work in the main window. Choosing its menu item again brings the open window to the front. These windows do not appear on the taskbar; they close with the main window.

![The Pattern Generator window with the list of generators open](images/generator-choices.png)

## Status bar

The status bar along the bottom shows what TPGC is connected to. Each entry has a dot that lights when the device is ready, and each is a button.

| Entry | Shows | Click to |
| --- | --- | --- |
| Pattern generator | The generator that is running, or **No pattern generator**. | Open the Pattern Generator window. |
| Meter | The connected meter, or **No meter**. | Go to the Calibration tab. |
| TV | The name of the connected LG TV, with **calibration mode** added while the TV is in calibration mode, or **No TV control**. | Open the LG TV window. |
| **Live Information** | | Show or hide the Live Information panel. |

Two badges can appear here:

- **USB unstable** appears beside the meter when its connection has dropped several times in the last 10 minutes. Hover over it for the details. See [Troubleshooting](Troubleshooting).
- **PGenerator ... available** appears when the connected PGenerator has a newer software version. Click it to open the PGenerator's web page, where the update is installed. Do not update it during a calibration.

![The status bar](images/status-bar.png)

## Live Information panel

Press **F9**, choose **View > Live Information**, or click **Live Information** in the status bar to open the panel on the right of the main window. It refreshes every second while it is open, and you can drag its left edge to resize it. TPGC remembers whether you left it open.

![The Live Information panel](images/live-information.png)

| Section | What it lists |
| --- | --- |
| **Display Output** | The generator and its state. For a PGenerator: resolution, signal mode, bit depth, format, colorimetry, range, the HDR metadata and the PGenerator's software version. For the TPGC Pattern Generator or a Companion: the display, whether HDR is on, output bit depth, the display's peak, the active ICC profile and the profile handling in use. For madTPG: the madVR version and output levels. |
| **Correction LUT** | The LUT that patches pass through, when one is selected. |
| **Patch on screen** | The code values, size, signal and name of the patch being shown. |
| **Meter** | The instrument, its display type and meter profile, and the number of connection drops in the last 10 minutes if there were any. |
| **Display control** | The connected TV. |

## Bars under the menu

Three bars can appear between the menu and the section tabs. Each one stays in view on every tab.

- **Showing** appears while a diagnostic pattern is on the display. It names the pattern and has a **Stop** button, so you can take the pattern off from any tab. See [Diagnostic patterns](Diagnostic-Patterns).
- A meter setup step appears when the instrument needs you to do something, such as placing it on its white tile. Do what the message says, then press the button to continue, or **Cancel**.
- A patch request appears in [Manual mode](Pattern-Generators#manual-mode). It names the patch to show on your own source. Press **Patch is on screen** (or Enter) once it is showing, or **Stop** to end the measurement.

## Notifications

Short messages appear in a box at the bottom right of the main window, for example when settings are saved or a device reconnects. An ordinary message disappears after 4 seconds, an error after 8. The **✕** on the box dismisses it at once. Errors have a red outline.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+1 to Ctrl+5 | Calibration, 3D LUT, Display Profiling, Meter Profiling, Patterns |
| Ctrl+G | Pattern Generator window |
| Ctrl+O | Sessions window |
| Ctrl+, | Preferences window |
| F9 | Live Information panel |
| F11 | Full screen |
| Alt+F4 | Exit |

## Closing TPGC

When you close the main window, a reading or series that is running is stopped first. TPGC then saves the current session, stops the pattern generator and disconnects the meter and the TV. While a longer job such as an Auto Cal is running, TPGC shows **Calibration in progress** and stays open until you finish or stop that job. If the session cannot be saved, you can keep TPGC open and try again, or close without the unsaved readings.

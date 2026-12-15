# Sessions and reports

TPGC saves every measurement run as it finishes and groups the runs into named sessions. This page covers continuing and starting sessions, the **Sessions** window, HCFR files, reports and CSV export, and backing up all of your settings and data.

## Runs and sessions

A **run** is one measured series: a 21 point greyscale, a ColorChecker, and so on. A run is saved when it finishes, and also when you stop it early. A **session** is the set of runs between one **Start new session** and the next, usually one sitting with one display.

Reading part of a series again (**Measure patch**, **Measure selection** or **Measure continuously**) does not create a new run. The new readings are merged into the saved run that is on the charts, replacing the earlier reading of each patch.

## Continuing or starting a session

When the **Calibration** tab opens and saved runs exist, a **Calibration session** card at the top of the left pane describes the last session: its name, how many runs it has and the newest run.

| Button | What it does |
| --- | --- |
| **Continue this session** | Restores every run of the session for the report and puts the newest run on the charts. New runs are added to the same session. |
| **Start new session** | Starts a session with empty charts. Type a name in the box beside the button first, or leave it empty for the default: the date, the signal mode and, when an LG TV is connected, its model. |
| **Decide later** | Closes the card without choosing. |

Starting a new session never deletes anything. Every earlier run stays in the Sessions window.

## The Sessions window

**File > Sessions...** (Ctrl+O) opens the list of saved runs.

![Sessions window with a run selected](images/sessions.png)

The left side lists the runs, newest first, grouped by session. Each group header gives the session name and run count and marks the current session. Each run shows its title, when it was measured, the number of readings (with "stopped early" for an unfinished run), the meter and the pattern generator. Select a run to see its readings on the right: patch, luminance, x, y, CCT and XYZ.

| Control | What it does |
| --- | --- |
| **New session** | Empties the Calibration charts and starts a new session, named from the box underneath (empty for the default name). Every run stays saved. |
| **Refresh** | Reads the list again. |
| **Open** | Opens the selected run's whole session in Calibration: every run of the session goes to the report, and the selected run to the charts and tables. |
| **Rename** | Renames the selected run. |
| **Rename session** | Renames the session the run belongs to. Every run of it carries the new name. |
| **Delete** | Deletes the selected run after a second click on **Confirm delete**. The saved file is removed and cannot be restored. The run in use in Calibration cannot be deleted. |

A session cannot be opened or started while a measurement is running.

## HCFR files

- **Export HCFR...** writes the newest greyscale, saturation and colour runs of the selected run's session, in that run's signal mode, to an HCFR v17 `.chc` file that HCFR can open. Select a run of the session you want first.
- **Import HCFR...** reads an HCFR `.chc` file into new saved runs. Older HCFR file versions are read as well. Existing runs are not changed, and neither is the display output.

The note under the buttons reports what was exported or imported.

## Reports

**Generate report...** under the charts on the Calibration tab writes one report of the series measured this session.

1. Click **Generate report...**. The **Generate Measurement Report** window lists every series of the session with its reading count and the time it was measured.
2. Under **Include series data**, tick the series you want.
3. Choose the **Output format**: **HTML** or **PDF**. PDF is printed by Microsoft Edge or Google Chrome in the background, and is unavailable if neither is installed.
4. Leave **Open the report when it is saved** ticked to view it straight away.
5. Click **Generate...** and choose where to save the file.

![Generate Measurement Report window](images/report-dialog.png)

Each series gets its own section with:

- When it was measured, the number of readings, the meter, and the analysis settings it was scored with (ΔE formula, RGB balance view, gamma, colour space and white point).
- Headline figures. For greyscale: average ΔE without the 0% step, peak luminance, black level, contrast ratio, average CCT and average gamma. For colour: the number of readings, average and highest ΔE, and peak and average luminance.
- The charts as pictures.
- The tables of readings, and for colour series the series averages.

A series keeps the scores it had when it was last on the charts. If you change an **Analysis** option afterwards, show the series again before generating the report if you want the new scoring in it.

While you measure, the list holds one entry per series: measuring the same series again replaces its entry with the new read. Continuing or opening a session restores every saved run as its own entry, in the order they were measured. To report the before and after reads of the same series together, open the session with **Open** in the Sessions window, then generate the report. **Clear readings** and **Start new session** empty the list.

Full Auto Cal can produce its own before and after report. See [LG Auto Cal](LG-Auto-Cal).

## Exporting readings as CSV

**Export CSV...** beside the report button saves the readings of the last run with their analysis as a `.csv` file, for a spreadsheet.

## Backing up settings and data

Everything TPGC keeps is in one data folder: settings, sessions, custom series, meter profiles, ICC profiles, LUTs and history. **File > Open Data Folder** opens it. On Windows it is `%LOCALAPPDATA%\TPGC`.

| Menu item | What it does |
| --- | --- |
| **File > Export Settings and Data...** | Writes the whole data folder to one `.tpgcbackup` file. |
| **File > Import Settings and Data...** | Restores a backup over the data folder. The backup replaces the settings, sessions, series, profiles and LUTs it contains. The files it replaces are first saved as `before-import-<date>.zip` in the `backups` folder of the data folder. Restart TPGC after the import. |

TV pairing keys are never written to a backup, so after importing on another computer you pair the TV again. A backup made by a newer TPGC cannot be imported until you update. See [LG TV control](LG-TV-Control) and [Preferences and updates](Preferences-and-Updates).

**File > Save Diagnostic Bundle...** is for bug reports and is no substitute for a backup: it saves system information, settings and logs for a bug report, without sessions, profiles or TV keys. See [Troubleshooting](Troubleshooting).

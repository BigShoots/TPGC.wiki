# Automation

Automation runs several LG calibrations one after another without you at the screen. Each job calibrates one picture mode in one signal format, for example SDR Filmmaker, then HDR10 Filmmaker, then Dolby Vision Cinema. TPGC switches the signal and the picture mode, measures, calibrates, and keeps the results of every job.

The **Automation** tab appears while an LG TV is connected. **View > Automation** (Ctrl+6) opens it too.

## What you need

- Everything that [LG Auto Cal](LG-Auto-Cal#what-you-need) needs.
- A [PGenerator](Pattern-Generators#pgenerator) if the jobs use different signals. Other pattern generators cannot switch between SDR, HDR and Dolby Vision, so with them every job must use the signal the TV is showing.

## How it is organised

- A **job** is one calibration: a signal format, a picture mode and all the settings for it.
- A **queue** is a list of jobs that run in order. You can keep several queues.
- A **recipe** is a saved job you can add to any queue. Editing a recipe does not change jobs already in a queue.

The page has the tabs **Queue**, **Saved Recipes**, **Live Run** and **History**.

## Building a queue

1. On the **Queue** tab, click **+ New queue**, or select one under **Selected queue**.
2. Click **+ Add job**, or choose a saved recipe and click **Add job**.
3. Fill in the job (below) and add it. Tick **Also Save as a Recipe** to keep it for other queues.
4. Add more jobs. Drag a job by its ⠿ handle to reorder it, or use **More > Move up** and **Move down**.
5. Click **Save queue**.

Later jobs in the same picture mode replace its settings and calibration. Earlier results stay in the history.

## Job settings

Give the job a **Job name** and choose the **Signal format** and **Picture mode**.

### Workflow

| Option | What it does |
| --- | --- |
| **Before Readings** | Measures the existing calibration with this job's settings. |
| **AutoCal** | Greyscale, then a 3D LUT or the Dolby Vision panel profile. Not available in HLG. |
| **Apply to All Inputs** | Copies this picture mode to the same mode on every input. This cannot be undone. |
| **After Readings** | Measures the final result and checks the quality limits. An OLED first rests on black for 90 seconds in SDR or 120 seconds in HDR. |
| **Measurement Sweeps** | Which series to measure before and after. |
| **Switch off panel protection (TPC/GSR) while measuring** | Stops the OLED's static-brightness limiter dimming long test patterns. Sent to 2020 and newer LG OLEDs, and switched back on when the run ends. |
| **Calibration level** | The same levels as in [LG Auto Cal](LG-Auto-Cal#calibration-levels). **Advanced** shows the separate settings. |

### Other settings

- **Display Use Case** sets the output for the job, as in the Auto Cal wizard.
- **Display Type and Meter Profile** are saved with the job, so later changes on the Calibration tab do not affect the queue.
- **Targets** are the transfer function, gamut, white point and the ΔE ITP the greyscale calibration aims for. If a grey cannot reach it, the closest result is kept.
- **TV Settings and 100% White Luminance** pins the TV's picture controls. Only ticked controls are applied. They are checked before the readings and applied again after the calibration reset. New jobs start with reference defaults; **Use TV Settings** copies what the TV has now, and **Restore Reference Defaults** goes back.
  - **Fixed Backlight / OLED Brightness** uses the panel light you set. Its 100% white is measured when the job runs.
  - **Target 100% White Luminance** adjusts the panel light to reach a luminance in cd/m² before an SDR calibration.
- **Measurement Options** are the output colour format, signal range, bit depth, patch window, patch delay and the settle time after a mode change.
- **Post-Reading Quality Limits** set an average and a maximum ΔE for each sweep. **Audit** flags a job that misses its limits and carries on. **Enforce** measures first, and copies the mode to the other inputs only if every selected sweep passes.

## Running a queue

- **Check Readiness** checks every job without calibrating. A TV that cannot report its picture mode gets a limited check.
- **Run queue** makes the same checks and then calibrates.

**When the batch finishes** chooses what the TV and generator are left on. Panel protection is switched back on either way.

![An Automation run with the live 3D LUT cube](images/automation-live-run.png)

While a batch runs, its progress, the **Live charts** and the **Activity log** stay on the page. The charts can count the luminance error in the ΔE (**Include luminance error**) or show it as a separate part of each bar (**Separate luminance error**).

- **Pause After Stage** finishes the current stage and then waits. **Resume** continues.
- **Stop** ends the batch. Finished jobs keep their results.
- **Edit pending jobs** changes jobs that have not started.

## History

The **History** tab lists finished runs. Open one to see the before and after readings and charts of each job. **Copy this run to an editable queue** makes a new queue with the same jobs. Uploads are also listed under [Calibration History](LG-TV-Control#calibration-history) in the LG TV window.

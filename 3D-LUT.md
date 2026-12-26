# 3D LUT

The **3D LUT** tab builds a 3D LUT from measurements, shows it as a cube, and exports it for video players, video processors and madVR. This page covers choosing a profiling series, building and exporting a LUT, the viewer, and importing LUTs.

![The 3D LUT tab with a LUT in the viewer](images/lut-page.png)

For an LG TV, [LG Auto Cal](LG-Auto-Cal) measures, builds and uploads the 3D LUT for you. Use **Build** on this tab for other devices, and use the rest of the tab to look at and export any LUT, including the ones Auto Cal made.

## What a 3D LUT does

A 3D LUT is a table that maps every input colour to a corrected output colour. A device that can load one (a video processor, madVR, a grading application or an LG TV) applies it to the picture, which corrects colours that greyscale and gamut controls cannot reach. TPGC measures how the display reproduces a set of patches and solves the table that brings those colours onto your targets.

## Building a 3D LUT

1. On the **Calibration** tab, connect the meter and set the display type, meter profile, patch size and **Targets** (signal, colour space, gamma). See [Calibration settings](Calibration-Settings). Calibrate greyscale first if the display allows it.
2. Start a pattern generator in **Devices > Pattern Generator...**. Manual mode cannot be used: a 3D LUT needs too many patches.
3. On the **3D LUT** tab, under **Profiling series**, click **Select Series...**, choose a **Method** and click **Load Series**.
4. Under **Build**, click **Build 3D LUT**. A dialog shows how many patches will be measured and which pattern generator is running (**Change...** opens the Pattern Generator window).
5. Choose the **Cube size** of the exported file, 17³ or 33³. This changes only the export, not the number of measurements. Larger cubes take longer to build after the readings finish.
6. Click **Start Measurement**. TPGC shows each patch and reads it. **Cancel** stops the run.
7. When the solve finishes, the **3D LUT Solved** dialog offers **Download .cube**, **Download .3dl** and **View in 3D**.

Nothing is sent to the display. The LUT is saved to the LUT library and stays listed under **Solved LUTs**.

The build dialog also has the tick box **Include greyscale (correct the grey axis in the LUT; clear it to leave greys unchanged)**.

If **Build 3D LUT** is unavailable, the line under the button says why: no series selected, no meter connected, or no pattern generator running.

### Profiling methods

| Method | Patches | What it measures |
| --- | --- | --- |
| **Matrix (5-point)** | 5 | White, red, green, blue and black. TPGC solves a gamut matrix that keeps white where it is and builds the whole cube from it. Fastest. Corrects the primaries and gamut, but measures no mid-level primaries and no mixed colours. |
| **Skeleton (multi-level WRGB)** | 45 | Black once, then white, red, green and blue at 11 levels from 5 to 100%. Tracks how the primaries change with level. Mixed colours inside the gamut are not measured. |
| **Hybrid 3³** (recommended) | 63 | The skeleton plus a 3×3×3 cube of colours at 0, 50 and 100%. The cube adds real mixed colours. The best default balance of time against accuracy. |
| **Hybrid 5³** | 161 | The skeleton plus a 5×5×5 cube (0, 25, 50, 75 and 100%). Use it when Hybrid 3³ still leaves error in mid-saturation colours. |
| **Hybrid 9³** | 765 | The skeleton plus a 9×9×9 cube. Slow. Use it when measured detail inside the gamut matters more than time. |
| **Lattice series** | N³ | A full N×N×N cube only, with no skeleton. Built-in sizes are 3³ (27 patches), 5³ (125), 9³ (729) and 17³ (4,913), plus any lattice you created. |

In the hybrid methods, patches that appear in both the skeleton and the cube are measured once.

With an HDR10 signal, only the matrix method is offered here. On an LG TV, [Auto Cal](LG-Auto-Cal#matrix--fine-tune) can fine tune that LUT with colours measured on the TV.

When you load a series other than the matrix, it is also loaded on the **Color** sub-tab of the **Calibration** tab, where you can see its patches and measure it like any other series.

### Custom lattice series

**Custom Series...** opens the list of lattice series you have made. **New Lattice...** opens the **Generate Lattice Series** dialog:

| Setting | What it sets |
| --- | --- |
| **Name** | The name of the series. |
| **Size (per axis)** | The number of nodes on each axis, from 3 to 50. |
| **Grey points** | The number of points in a grey ramp measured before the cube, up to 101. 0 means none. |
| **Skip below %** | Leaves out nodes whose luma is below this percentage (0 to 50). Very dark patches are hard to measure well. |
| **Order** | **Spread (thermal-safe)** steps through the cube so that patches measured one after another are far apart in colour. **Grid order** measures the cube in sequence. |
| **Spacing** | **Signal-uniform** spaces the nodes evenly in signal. **Light-uniform** spaces them evenly in light. |
| **Reverse order** | Reverses the order of the nodes. |

The dialog shows the patch count and an estimate of the measuring time as you change the settings. **Save** stores the series and selects it.

In the **Custom Series** list, **Use Series** selects a series, **Edit...** and **Delete** change the list, **Export...** saves the selected series to a `.json` file, and **Import...** adds series from such a file, for example from another computer.

## Solved LUTs

Every LUT built here, built by LG Auto Cal or imported is listed under **Solved LUTs**, newest first, with its format, file size and date. **Refresh** reads the list again.

| Button | What it does |
| --- | --- |
| **View** | Shows the LUT in the cube viewer. |
| **.cube** | Saves a `.cube` file, for Resolve, video processors and most other software. |
| **.3dl** | Saves a `.3dl` file. |
| **.3dlut** | Saves a madVR `.3dlut` file. HDR `.cube` LUTs are not converted for madVR, except LUTs whose names start with `icc_`. |
| **To madVR** | Loads the LUT straight into madVR. Shown only while madTPG is the pattern generator. See [madVR and madTPG](madVR-and-madTPG). |
| **Delete** | Deletes the LUT from the library, after asking. |

Under **madVR** in the left column, **Keep sent LUTs in madVR settings** keeps a LUT you send with **To madVR** in madVR's settings. Without it, the LUT lasts for the madVR session.

## Viewing a LUT

Click **View** on a LUT to show it in the cube viewer. A hollow square marks each input node and a filled dot shows where the LUT sends it, with a faint line between the two. The longer the line, the further that colour is moved. Drag to rotate, use the mouse wheel to zoom, and double-click to reset the view.

| Control | What it does |
| --- | --- |
| **Targets** | Shows or hides the input squares and the connecting lines. |
| **Full lattice** | Draws every node. When it is off, at most nine nodes per axis are drawn. |
| **Marker size** | Changes the size of the squares and dots, from 0.2 to 5. |

## Importing LUTs

Under **LUT Tools**:

- **Import .cube...** reads a `.cube` file, checks it and adds a copy to the LUT library. A preview shows its size, domain, value range and whether its neutral axis is monotonic. From the preview you can click **View in 3D**, or convert the cube with **.3dl** or **.3dlut**. For the madVR conversion, choose the **madVR gamut** (BT.709, DCI-P3 D65, DCI-P3 DCI or BT.2020) and tick **HDR10** if it is an HDR LUT.
- **Import madVR .3dlut...** adds a madVR LUT to the library.

## Uploading to an LG TV

Under **LG TV**, **3D LUT AutoCal...** measures a series and uploads the solved LUT to the TV's current picture mode, or uploads a `.cube` from the library without measuring. See [LG Auto Cal](LG-Auto-Cal#3d-lut-only-sdr-and-hdr10).

## Checking a LUT

You can measure the display with a LUT applied without loading the LUT into any device. On the **Calibration** tab, choose the LUT as the **Correction LUT** under **Targets**. TPGC then passes every measurement patch through the LUT before it is shown. Measure the same series with and without it to compare before and after. See [Calibration settings](Calibration-Settings).

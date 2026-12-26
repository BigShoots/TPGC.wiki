# Measuring with a meter

This page covers the **Calibration** tab: connecting a meter, reading single patches and whole series, and reading the greyscale and colour charts. Measurements are taken with the ArgyllCMS tools that are installed with TPGC.

## Supported meters

TPGC lists every instrument that ArgyllCMS finds on this computer. It recognises these models by name:

- Calibrite / X-Rite i1Display Pro Plus and the rest of the i1Display Pro family (colorimeters)
- X-Rite i1Pro, i1Pro 2 and i1Pro 3 (spectrophotometers)
- X-Rite i1Studio / ColorChecker Studio and ColorMunki Photo / Design (spectrophotometers)
- Datacolor Spyder 5 and SpyderX
- ColorVision Spyder
- X-Rite HueyL
- Sequel Chroma 5

To try the app without hardware, choose **Simulated meter (no hardware)** in the **Instrument** list, or click **Use simulated meter** when no meter is found. The simulated meter returns the readings of a deliberately uncalibrated display for whatever patch is on screen, so the charts behave as they would on a real panel.

## Connecting the meter

1. Start a pattern generator in **Devices > Pattern Generator...**. The **Pattern generator** card on the Calibration tab shows the one in use, and **Change...** opens the same window. See [Pattern generators](Pattern-Generators).
2. Plug the meter in and click **Look for meters** in the **Meter** card.
3. Choose the meter under **Instrument**.
4. Choose the **Display type**: one of the two measurement modes (**Mode: Non-refresh display**, **Mode: Refresh display**) or the panel technology, such as **OLED and emissive: WOLED** or **LCD: White LED**.
5. Leave **Meter profile** on **Auto**, or pick a CCSS or CCMX for your display. See [Meter profiles](Meter-Profiles).
6. Click **Connect**. The status line under the buttons shows the connected meter and the correction in use.

**Instrument**, **Display type** and **Meter profile** can only be changed while the meter is disconnected. Click **Disconnect** first.

Some meters need a calibration of their own. **Calibrate meter** appears for those: a spectrophotometer asks for its white tile and a Spyder for a covered sensor. The request appears in a strip under the menu bar. Follow it and click **Continue**, then aim the meter at the patch area of the screen and click **Device ready**.

If no meter is found, check that **ArgyllCMS tools** under **Options > Preferences...** shows a folder and not **Missing from this installation**. See [Troubleshooting](Troubleshooting).

## Before you measure

1. Set the signal the generator sends. For a PGenerator this is **Devices > Output Signal...**. See [Output signal](Output-Signal).
2. In the **Targets** card, set **Signal** to match, then the **Colour space** and **Gamma / EOTF** you are calibrating to.
3. In **Patches and timing**, choose the **Patch size**. Changing the display type sets a starting value: 2% for QD-OLED, 10% for OLED, full field for LCD and projectors.

Every setting in the left pane is explained in [Calibration settings](Calibration-Settings). The button at the top right of the **Meter** card folds the meter and target settings away once they are set, leaving a one-line summary.

## Reading a series

The Calibration tab has three sub-tabs: **Greyscale**, **Color** and **Auto Cal**. The first two are for measuring by hand. **Auto Cal** is described in [LG Auto Cal](LG-Auto-Cal).

1. Choose **Greyscale** or **Color**, then a series from the list underneath.
2. Click **Measure series**. Each patch is shown and read in turn. The progress line names the patch being read and counts the steps.
3. When the series is done, click any thumbnail to select that patch. The generator shows it, its last reading fills the reading panel and the charts dim everything else.

![Calibration tab after a greyscale series](images/calibration-greyscale.png)

Thumbnail borders show the state of each patch: green for measured, orange for the one being read, blue for selected.

To read part of a series again:

| Button | What it does |
| --- | --- |
| **Measure patch** | Reads the selected patch once and merges the reading into the charts at that step. With no patch selected it reads whatever is under the meter. |
| **Measure selection (n)** | The same button once several thumbnails are selected. Ctrl-click adds or removes a thumbnail, Shift-click or a drag selects a range. Only those patches are read, and the white (and black) the analysis needs are added if no earlier reading of them is kept. |
| **Measure continuously** | Reads the selected patch over and over until you click **Stop**. Click another thumbnail and the readings follow it. Use this while you adjust a control on the display. |
| **Stop** | Ends a series or a continuous read. The reading in progress finishes first. |
| **Clear selection** | Deselects the thumbnails. |
| **Clear readings** | Removes the readings and charts of the tab. Settings are kept. |

The charts belong to a signal mode. When you change the mode, the last readings of that mode come back, or the charts are empty if there are none.

**Measure series** starts from empty charts. The other buttons add to what is there. If you read a grey or colour patch before any white has been measured, TPGC reads the white of the series first, because the analysis is scaled from it.

A reading that stalls or fails is recovered once: the meter is restarted, the patch is shown again and it is read with a longer time limit.

When the generator is the LG TV's own pattern generator, TPGC reminds you to play the picture mode clip for the signal before a series, and refuses to run a series whose signal does not match what the TV is playing. See [Picture mode clips](Picture-Mode-Clips).

### Greyscale series

| Series | Use |
| --- | --- |
| **Greyscale 2 point** | Two-point white balance. Shows the RGB balance and ΔE of a low and a high patch while you adjust the display's 2-point controls. See below. |
| **Greyscale 11 point**, **Greyscale 21 point** | Standard greyscale checks in 10% or 5% steps. 21 point is the default. |
| **Greyscale HDR 30 point** | Offered when **Signal** is HDR10. |
| **Greyscale 101 point** | Every 1%, for a detailed look at gamma tracking. |
| **Greyscale LG ladder** / **Greyscale LG HDR ladder** | The points LG TVs calibrate at: 26 in SDR, 20 in HDR10 and Dolby Vision. |

With **Greyscale 2 point** selected, a panel under the buttons sets the **Low patch (%)** and **High patch (%)**, either as a percentage or as the **Code** sent. The defaults are 30 and 100. Each result is drawn as red, green and blue balance bars (100 is neutral at the target white) with a fourth bar for ΔE. The **Grey ΔE** list in this panel chooses the formula for that fourth bar only.

For the 11, 21, HDR 30 and 101 point series, **Custom values...** opens a small panel (the button reads **Custom values (on)** while custom values are in use):

- **Use custom greyscale values** sends your own stimulus for each labelled step. The charts and targets stay on the labelled steps.
- **Edit values...** opens the **Custom Greyscale Values** window, where you type the stimulus for each step of the 11 point or 21 point set. Values must rise from one step to the next. **Apply to all modes** edits one profile shared by every signal mode; without it the values belong to the signal mode shown. **Reset defaults** restores the standard steps.
- **Export...** and **Import...** save and load the values as a `.json` greyscale profile.

### Colour series

| Series | Patches |
| --- | --- |
| **ColorChecker Classic + primaries (30)**, **ColorChecker Classic (24)** | The 24 ColorChecker Classic colours, with or without the six fully saturated primaries and secondaries. |
| **HCFR GCD + primaries (30)**, **HCFR GCD Classic (24)** | The same colours with HCFR's values, for comparing with HCFR. |
| **ColorChecker SG (up to 96)**, **SG skin tones (up to 19)** | The larger ColorChecker SG set, or only its skin tones. |
| **Saturation sweep (24)** | Saturation steps for each primary and secondary. |
| **HCFR constant luminance saturation sweep (30)** | A saturation sweep that holds each hue's luminance. |
| **HDR content colours (up to 50)**, **extended (up to 120)** | Colours at the brightness they have in HDR pictures, such as skin, skies, plants and fire. For HDR10, and for Dolby Vision in Absolute map mode. |
| **MacLeod-Boynton hue circle (37)**, **focal colours (8)**, **OSA-UCS map (64)** | Series for the cone chromaticity diagrams. Choosing one switches the chromaticity chart to the matching diagram. |

### Custom series

**Custom Series...** at the top of either list opens the **Custom Series** window, a library of your own patch lists.

- **New Greyscale** and **New Color** open the editor. Give the series a name and a **Range**, then add patches with **+ Add Patch**. Type either the 8-bit or the 10-bit code and the other is filled in. Drag the handle at the left of a row to reorder. A colour patch can carry its own target chromaticity (**Tgt x**, **Tgt y**), and an HDR series a **Target Y (cd/m²)**; left blank, targets are derived from the patch codes.
- **Import...** reads patch lists from a CalMAN CSV, a ColourSpace CSV or a CalMAN CCFX file. A CCFX file can hold many series, and you choose which to import and set the name, bit depth, mode and range of each.
- **New 3D LUT Lattice...** opens the lattice generator of the [3D LUT](3D-LUT) tab.
- In the list, **Load** closes the window and loads the series into the charts, **Edit** reopens the editor, **CalMAN** and **CSpace** export the series as a CalMAN 8-bit CSV or a ColourSpace CSV, and **Delete** removes it after a confirmation.

A custom series is written for one signal mode and one code range. The list is filtered to the current signal and range unless **Show all modes & ranges** is ticked. A loaded series appears in its list as **Custom Series**, with its name shown underneath.

## The reading panel

The panel beside the charts shows the selected patch, or the latest reading while a series runs.

- A table of **Measured**, **Target** and **Deviation** for luminance (**Y (cd/m²)**), **x**, **y**, **u′ v′** and **CCT**.
- The ΔE of the reading, coloured green under 1, orange under 3 and red above.
- **Target** and **Measured** colour swatches.
- **Wire RGB**: the code values sent for the patch. **Measured RGB**: the measured response on the same code scale.
- **ΔY**, **Measured XYZ** and **Target XYZ**.
- For a grey patch, **RGB balance** bars, where 100% is neutral at the target white. For a colour patch, **RGB** bars against the patch's target and **xyY** bars showing chromaticity and luminance error around 100%.

While you inspect an older reading during a run, **Follow live** returns the panel to the patch being read.

## Greyscale charts

- **Luminance / EOTF**: two views of the same chart. **Luminance** plots measured luminance at each step, with an optional **Log scale**. **EOTF** plots measured output against the target curve as a percentage of white, or in cd/m² with **Absolute** ticked. **Per-channel** adds the red, green and blue EOTF, each against the same channel of white.
- **ΔE**: the error of each step. The chart title names the formula and reference in use, and the summary gives the minimum, average and maximum without the 0% step.
- **RGB balance (%)**: how far red, green and blue are from the target white at each step.
- **Gamma**: the measured gamma at each step against the target, with the average. For HDR signals the chart is titled **Gamma (PQ-equivalent)** or **Gamma (HLG-equivalent)**. **Per-channel Y** adds a curve for each colour channel. When HDR readings reach the panel's peak before 100%, **Show above peak** also plots the steps from the point where the display stops getting brighter. Those steps are still left out of the average.

Hover over a point for its full read-out. Click a point or bar to select that patch.

Under the charts, the **Results** table lists every step: luminance and target, x, y, CCT, gamma, R, G and B percentages, ΔE and the measured XYZ. The line under the thumbnails sums up the run: white and black luminance, contrast, average gamma, and average and highest ΔE.

How the greyscale is scored (reference, formula, RGB balance view, meter noise) is set in the **Analysis** card. See [Calibration settings](Calibration-Settings#analysis).

## Colour charts

![Colour charts after a ColorChecker series](images/calibration-color.png)

- **Chromaticity chart**: target squares mark where each patch should land, and the measurements are plotted against them. The list above it changes the diagram: **CIE 1931 xy**, **CIE 1976 u′v′**, two MacLeod-Boynton diagrams and a cone-opponent diagram. The checkboxes show or hide the **Targets**, the **Gamut** outlines (the target gamut dashed, plus the measured gamut), the spectral **Locus** and the **ΔY rings**. The button at the end of the row expands the chart to full width.
- **3D**: turns the chart into a 3D view with luminance as height. Left-drag rotates, right-drag pans, the wheel zooms and a double-click resets the camera. **xyY axes** puts chromaticity on the floor and Y upwards. **Drop lines** draws a line from each point to the floor.
- **RGB cube (signal R G B)**: the patches of the series placed by the code values sent.
- **ΔE chart**: the error of every patch. Bars are green under 1, orange under 3 and red above. The title names the formula.
- **Results** and **Averages**: the tables behind the charts. **Results** lists each patch with measured and target x, y and Y, **Y err %**, ΔE and CCT. **Averages** gives the count, average Δx, Δy and luminance, and the average and highest ΔE for each group and overall.

Colour errors need a white reading, so a partial run without one shows patches but no ΔE.

### Luminance error

By default the colour ΔE is chroma only: each target is compared at the luminance that was measured. Tick **Include luminance error (color)** in the **Analysis** card to count luminance as well. **Separate luminance error (color)** then splits each bar into the colour-only error and a luminance cap.

With luminance included and **ΔY rings** ticked, the selected measurement on the chromaticity chart gets a ring sized by its luminance error: green under 1%, orange under 3%, red beyond. ▲ means brighter than the target and ▼ dimmer.

## Saving results

Every finished or stopped run is saved automatically as part of the current session. See [Sessions and reports](Sessions-and-Reports).

- **Export CSV...** saves the readings of the last run with their analysis.
- **Generate report...** writes an HTML or PDF report of the series measured this session.

## Checking a correction

To see what a 3D LUT changes without loading it into the display, measure the same series twice: once with **Correction LUT** set to **None**, then with the LUT selected. To see what a computer's ICC profile changes, use the TPGC Pattern Generator or Companion and switch **Profile handling** between **None (no profile correction)** and the system entry. Both settings are described in [Calibration settings](Calibration-Settings).

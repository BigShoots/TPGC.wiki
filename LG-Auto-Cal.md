# LG Auto Cal

LG Auto Cal calibrates an LG TV from the computer. TPGC shows the patches, reads your meter and writes the corrections into the TV's picture mode over the network. This page covers Full Auto Cal, the single stages, and exactly what each stage does in SDR, HDR10 and Dolby Vision.

## What you need

- An LG TV connected in TPGC. See [LG TV control](LG-TV-Control).
- A real meter, connected on the **Calibration** tab, with the right [meter profile](Meter-Profiles). Auto Cal does not run with the Simulated Meter.
- A running pattern generator (**Devices > Pattern Generator...**). See [Pattern generators](Pattern-Generators). If you use **LG TV (internal)**, read [Picture mode clips](Picture-Mode-Clips) first. That page also says where to [download the clips from GitHub](Picture-Mode-Clips#downloading-the-clips-from-github).
- The signal set to SDR, HDR10 or Dolby Vision under **Targets** on the **Calibration** tab. Auto Cal does not run in HLG.

A 3D LUT can be uploaded only to TV models for which TPGC knows the 3D LUT size (17³ or 33³). On other models the 3D LUT stage reports that nothing can be uploaded.

## Before you start

- Let the TV warm up.
- Turn off energy saving and other picture features that change the image on their own. You can do this from **Display Control** in the LG TV window.
- Put the meter on the centre of the screen and darken the room.
- Feed the TV the signal you want to calibrate. The TV keeps separate picture modes for SDR, HDR10 and Dolby Vision, and a calibration goes into the mode for the signal it is receiving.

## The Auto Cal tab

On the **Calibration** tab, the strip above the charts has three sub-tabs: **Greyscale**, **Color** and **Auto Cal**. Choose **Auto Cal**. The **LG TV connection** card appears in the left column, so you can connect to the TV from here.

![Auto Cal sub-tab of the Calibration tab](images/calibration-autocal.png)

The picture shows the tab with a TV connected and **Signal** set to HDR10.

The tab offers **Full Auto Cal** and, under **Individual steps**, the single stages for the current signal:

| Signal | Individual steps |
| --- | --- |
| SDR | **Greyscale only**, **3D LUT only** |
| HDR10 | **Greyscale only**, **3D LUT only**, **Tone Map** (with **Shadow Fix**) |
| Dolby Vision | **Greyscale only**, **DV Config** |

## What each stage does, by signal

All Auto Cal readings are taken with the CIE 1931 2° observer, whatever observer is set in Measurement Options. TPGC switches the meter for the run and switches it back afterwards.

### SDR

| Stage | What TPGC does |
| --- | --- |
| Reset | Resets the picture mode's settings to the TV's defaults, clears the white balance points, then in calibration mode writes Brightness 50, Contrast 85, panel light 80 and Colour 50, an identity colour matrix, a unity 3D LUT and an identity 1D LUT. |
| 100% luminance | Shows 100% white and reads it continuously while you set the panel light. The value you leave it at becomes the calibration peak. |
| Greyscale | Calibrates the TV's 1D LUT to your gamma target on the LG greyscale sequence: 26 points with a YCbCr Limited signal (up to the 109% super-white peak), 24 points with a Full range or RGB Limited signal. The peak is calibrated first, then 50%, 25% and 75%, then every point from the top down. 0% is read for black level. |
| 3D LUT | Measures the profiling series you chose, solves a colour-only 3D LUT (the greyscale stays with the 1D LUT), saves it to the LUT library and uploads it. TPGC verifies the upload by reading the LUT back from the TV, on TVs that allow it. |
| Finish | Smooths the low end of the 1D LUT and uploads it once more. |
| Fine tune (optional) | Measures colours through the 3D LUT and corrects it. See [Matrix + Fine tune](#matrix--fine-tune). |

### HDR10

| Stage | What TPGC does |
| --- | --- |
| Reset | In calibration mode, writes an identity colour matrix, a unity 3D LUT in the TV's BT.2020 slot and an identity 1D LUT. The picture settings are not reset. |
| Greyscale | Calibrates the 1D LUT on the 20-point HDR sequence. 100% is calibrated first and its measured luminance becomes the peak reference. Then come 5%, 20%, 40%, 60% and 80%, the 100% point once more, and every point from the top down. 0% is read for black level. |
| 3D LUT | Measures the 5-patch matrix series (white, red, green, blue and black), solves a matrix 3D LUT and uploads it, verified in the same way as in SDR. |
| Tone map | Uploads the HDR tone map at the calibrated peak, together with the calibrated curve. In Full Auto Cal this happens only when the TV verified the 3D LUT. |
| Shadow Fix (optional) | Leaves calibration mode, measures the greys from 5% up to where the TV's highlight roll-off starts, and corrects the tone curve. Takes about 5 minutes. Runs only when the tone map was uploaded. |
| Fine tune (optional) | Measures colours through the 3D LUT and corrects it. See [Matrix + Fine tune](#matrix--fine-tune). |
| Finish | Smooths the low end of the tone curve, unless the Shadow Fix already did. |

### Dolby Vision

| Stage | What TPGC does |
| --- | --- |
| Reset | In calibration mode, writes an identity colour matrix, a unity 3D LUT and an identity 1D LUT. |
| Greyscale | Calibrates the 1D LUT on the HDR sequence, as for HDR10. With a PGenerator, TPGC sets its Dolby Vision map mode to Relative for the run and restores it afterwards. |
| DV Config | Measures black, white, red, green and blue at the measurement patch size (never full field) and writes the Dolby Vision configuration to the picture mode: Tmax from white, Tmin from black, and the measured primaries. |
| Shadow Fix | Sets the map mode to Absolute, rests an OLED on black for 2 minutes, measures the 5 to 65% greys and corrects the 1D LUT. Part of Full Auto Cal at both levels, and adds about 7 minutes. If it is stopped, the calibrated greyscale from before the fix goes back on the TV. |

Dolby Vision has no 3D LUT and no tone map stage. The DV Config takes their place.

After each map mode change TPGC shows a grey patch and waits 8 seconds, because the TV drops the signal for a moment and does not accept a calibration until it is back.

## Picture modes that take a calibration

Full Auto Cal offers only the picture modes that can hold calibration data:

| Signal | Picture modes |
| --- | --- |
| SDR | Expert Bright, Expert Dark, Cinema, Filmmaker, Game, Technicolor Expert |
| HDR10 | HDR Cinema, HDR Filmmaker, HDR Game, HDR Technicolor Expert |
| Dolby Vision | DV Cinema, DV Cinema Home, DV Filmmaker, DV Game |

The list shows the names your TV's menu uses, and not every TV has every mode. Vivid, Standard, Auto Power Save, Sports and Personalised Picture are not offered.

## Running Full Auto Cal

Full Auto Cal runs every stage for the current signal in one pass, with optional before and after measurements. In SDR and HDR10, the TV stays in one calibration session from the start of the greyscale stage until the Shadow Fix or the fine tune, which measure the finished picture.

Click **Full Auto Cal**. A wizard titled **LG Auto Cal** opens. The step name is shown at its top right.

1. **Display type.** Choose the **Panel technology** and the **Meter profile**. TPGC then sets the patch size and pattern insertion for you: a 10% window with pattern insertion for OLED, a 10% APL pattern without insertion for LCD and QNED. Click **Continue**.

2. **Workflow.** The wizard lists the stages it will run. Under **Picture mode**, choose the mode in **Calibrate into**. TPGC switches the TV to it. On TVs that cannot report their picture mode, set the same mode with the remote and tick the box confirming the TV is in it. If the TV is in any other mode, the calibration is written to the selected mode and does not change what you see.

   ![Full Auto Cal workflow step](images/autocal-wizard-workflow.png)

   Under **Options**:

   | Option | Signal | What it does |
   | --- | --- | --- |
   | **Calibration level** | All | How thorough the run is. See [Calibration levels](#calibration-levels). **Advanced** shows the settings below. |
   | **Dark Detail** | SDR, HDR10 | Calibrates extra patches between the standard points, mostly in the dark end. Adds roughly 20 minutes. |
   | **Tone Mapping Shadow Fix** | HDR10 | Adds the Shadow Fix stage. Adds about 5 minutes. |
   | **3D LUT** | SDR, HDR10 | How the 3D LUT is made. **Matrix + Fine tune** is recommended, and **Matrix + Thorough fine tune** measures more colours. Both signals also have the matrix alone (5 patches). SDR adds Skeleton WRGB (45), Hybrid 3³ (63), Hybrid 5³ (161), Hybrid 9³ (765) and lattice series, which can be fine tuned afterwards. Every choice produces a LUT of the size your TV takes. See [3D LUT](3D-LUT#profiling-methods). |

3. **Pre-Cal report.** **Measure Pre-Cal** measures Greyscale 21pt, ColorChecker and Sat Sweep as the display is now, for the before side of the report. **Skip Pre-Cal** goes on without it. If an earlier run stopped before finishing, **Use saved Pre-Cal** reuses its measurements.

4. **Use case** (SDR and HDR10). **What will this display be used for?** sets the HDMI format the calibration is built on:

   | Choice | Output format |
   | --- | --- |
   | **PC Monitor** | RGB, Full range, 10-bit |
   | **TV / Movies** | YCbCr 4:4:4, Limited range, 10-bit |
   | **Game Console** | RGB, Full range, 10-bit |
   | **Keep current output settings** | No change (the default) |

   ![Display Use Case step](images/autocal-wizard-use-case.png)

   TPGC can change the output format only on a PGenerator. With any other generator, choose **Keep current output settings** and set the format on the source. In SDR, **TV / Movies** preselects BT.1886 on the next step and the other two formats preselect Gamma 2.2. Dolby Vision skips this step.

5. **Gamma target** (SDR only). Choose **BT.1886** for films and TV in a dim room, **Gamma 2.2** for PC monitors, consoles and brighter rooms, or **sRGB** for desktop and colour-managed work. HDR10 and Dolby Vision have a fixed target.

6. **Picture mode reset.** Click **Reset**. The reset stage in the tables above runs. When it finishes, leave the wizard open, adjust any TV settings the calibration should be built on, then click **Continue**.

7. **100% luminance** (SDR only). The wizard shows the live luminance of 100% white. Move the panel light slider (OLED Pixel Brightness or Backlight) until it reads your target peak. If the TV does not let TPGC change the panel light, set it with the remote. After Auto Cal the calibrated 100% usually lands about 15% lower than this value, so set it a little above your goal. Click **Continue**.

   ![100% luminance step with the live white reading](images/autocal-luminance.png)

8. **Start.** Set **Target ΔE (ITP)** (0.5 by default, from 0.1 to 10) and click **Start**.

While the run is going, the wizard steps aside and the Calibration charts fill in live. A bar above the charts shows the stage and progress, with a **Stop Auto Cal** button. While a 3D LUT is being built, a live cube shows how far the LUT moves each colour and the ΔE 2000 of the measured ones. During the Shadow Fix the charts do not move. A panel shows the step it is on and how each shadow grey measures against its target.

Where a point cannot reach the target ΔE, the closest result is kept.

### Results

When the stages finish, the wizard returns with the results: a summary line, the total calibration time, and a table of the greyscale points with their luminance, target, ΔE ITP and number of attempts.

![Full Auto Cal results](images/autocal-results.png)

- **Generate Post-Cal Report** measures Greyscale 21pt, ColorChecker and Sat Sweep again, asks where to save the report and opens it. An OLED first rests on black, for 90 seconds in SDR and 120 seconds in HDR, because it reads dark greys too bright right after bright patches. If you measured a Pre-Cal, the report compares before and after, and before and after charts appear on the **Auto Cal** tab.
- **Apply to All Inputs** asks the TV to copy the calibrated picture mode's settings to the same mode on every other input, replacing what they held. The TV's answer appears next to the button. You can also do this on the TV, under the advanced picture settings for the mode.
- **Retry upload** appears if the TV did not verify the 3D LUT. It sends the same LUT again. Nothing is measured again.
- **Close** closes the wizard.

## Calibration levels

| Level | SDR | HDR10 | Dolby Vision |
| --- | --- | --- | --- |
| **Fast** | Greyscale and a matrix 3D LUT from 5 patches | The same | - |
| **Standard** | Fast, plus a fine tune with 36 colours | Fast, plus the Tone Mapping Shadow Fix and a fine tune with 53 colours | Greyscale, DV Config and Shadow Fix |
| **Thorough** | Dark Detail, then a fine tune with 96 colours | Dark Detail, the Shadow Fix, then a fine tune with 98 colours | Standard with Dark Detail |
| **Advanced** | Choose each setting yourself | The same | - |

In SDR, Standard takes about 5 minutes longer than Fast, and Thorough about 30 minutes longer than Standard. In HDR10 the steps are about 20 and 45 minutes. In Dolby Vision, Thorough takes about 20 minutes longer than Standard.

## Matrix + Fine tune

1. White, red, green, blue and black are measured, and a matrix 3D LUT is made from them and loaded on the TV.
2. A set of colours is measured through that LUT: 36 in SDR and 53 in HDR10, or 96 and 98 in the Thorough set, which also covers dim colours.
3. The parts of the LUT that are off are corrected and measured again, up to twice.

A correction is kept only if the average error goes down and the highest does not go up. Greys are not changed, so the greyscale calibration stays as it is. Allow about 6 minutes in SDR and 10 to 20 minutes in HDR10, or about 40 minutes for the Thorough set.

The bright patches of a fine tune leave an OLED reading high near black for a few minutes. Let it rest for about 3 minutes before you measure dark greys. The fine tune has not been tested on a tandem OLED (LG G5, G6 and the 77 and 83 inch C6).

To run the same correction on a 3D LUT you already have, see [Fine tuning a 3D LUT](LG-TV-Control#fine-tuning-a-3d-lut).

## Running one stage

### Greyscale only

**Greyscale only** runs the reset and greyscale stages for the TV's current picture mode. The wizard has up to seven steps: display type, use case (SDR and HDR10), gamma target (SDR), options (**Dark Detail**), picture mode reset, 100% luminance (SDR) and start. They work as in Full Auto Cal. There is no picture mode list, no Pre-Cal report and no colour stage.

After an HDR10 greyscale run, the results offer **Upload Tone Map**, which measures the peak and uploads the tone map for the calibrated white. If a run fails on a pattern, a reading or an upload, **Retry** restarts the calibration with the same settings.

### 3D LUT only (SDR and HDR10)

**3D LUT only** opens the **3D LUT AutoCal** dialog on the **3D LUT** tab. Calibrate the greyscale first.

1. Choose the **Method**: one of the profiling methods, or **Imported .cube (upload only, no measuring)**. In HDR10 the methods are Matrix + Fine tune, Matrix + Thorough fine tune and the matrix alone, or an imported cube.
2. For a lattice, choose the series under **Lattice**. For an imported cube, choose it under **.cube to upload**.
3. **Export cube size** (17³ or 33³) sets the size of the copy saved to the LUT library. The TV always gets the size it uses.
4. Click **Start**.

TPGC resets the TV's 3D LUT to unity, measures the series, solves the LUT, saves it to the library and uploads it to the TV's current picture mode. An imported cube is uploaded without measuring and is resampled if its size differs from the TV's.

### DV Config (Dolby Vision)

**DV Config** shows a short description and the **Measure & Upload DV Config** button. It measures the five patches and uploads the Dolby Vision configuration to the active Dolby Vision picture mode, then reports the Tmax and Tmin it wrote.

The profile is measured with the Dolby Vision map mode set to Relative. With a PGenerator, TPGC switches it and switches it back. With another source, set it yourself. See [Output Signal](Output-Signal).

### Tone Map and Shadow Fix (HDR10)

**Tone Map** opens a panel with two buttons:

- **Measure & Upload** flashes 100% white briefly, reads the peak, turns the white off and uploads the HDR tone map at that peak. The flash is short so that the panel does not heat up.
- **Shadow Fix** runs the Tone Mapping Shadow Fix on a picture mode that is already calibrated. It reloads the 3D LUT and tone curve saved by the last calibration of that mode, measures the 5 to 65% greys, trims the tone curve and saves the result to the TV. It takes about 5 minutes. Keep the meter on the screen. It needs an HDR10 calibration of the mode in the [Calibration History](LG-TV-Control#calibration-history).

## Stopping a run

**Stop** in the wizard, or **Stop Auto Cal** above the charts, ends the run. TPGC takes the TV out of calibration mode. If the TV does not confirm leaving calibration mode, the message says so. Restart the TV before another calibration.

## Afterwards

- Every final upload is listed under **Calibration History** in the LG TV window, where you can download it or upload it again. See [LG TV control](LG-TV-Control#calibration-history).
- 3D LUTs are also saved to the LUT library on the [3D LUT](3D-LUT) tab, where you can view and export them.
- Check the result with a few measurement series. See [Measuring with a meter](Measuring-with-a-Meter).

To calibrate several picture modes or signals in one unattended run, use [Automation](Automation).

If a run stops with an error, the message says which step failed. See [Troubleshooting](Troubleshooting).

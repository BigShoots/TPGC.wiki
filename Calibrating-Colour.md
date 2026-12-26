# Calibrating colour

Greyscale calibration makes every shade of grey neutral and the right brightness. Colour calibration then makes the colours themselves land on target: the primaries (red, green, blue), the secondaries (cyan, magenta, yellow) and everything between them. This page helps you choose a method for your display and links to the page that covers each one in detail.

Calibrate greyscale first. Colour corrections are built on top of it, and a 3D LUT made on an uncalibrated greyscale has to fix both at once.

## Which method to use

| Display | Method | Page |
| --- | --- | --- |
| LG TV with calibration support | A 3D LUT or Dolby Vision configuration, measured and uploaded to the TV automatically | [LG Auto Cal](LG-Auto-Cal) |
| Any display fed by madVR, a video processor or a LUT box | A 3D LUT you build in TPGC and load into that device | [3D LUT](3D-LUT) |
| Computer monitor | An ICC profile | [Display profiling](Display-Profiling) |
| Any other TV or projector | The display's own colour management (CMS) controls, adjusted by hand while TPGC measures | [Below](#calibrating-colour-by-hand) |

## Step 1: Measure where you are

Before changing anything, read two colour series on the **Color** sub-tab of the **Calibration** tab. See [Measuring with a meter](Measuring-with-a-Meter#colour-charts).

- **ColorChecker Classic + primaries (30)**: the ColorChecker colours plus the six fully saturated colours. This shows overall accuracy with real-world colours such as skin tones.
- **Saturation sweep (24)**: each primary and secondary at 25, 50, 75 and 100% saturation. This shows whether errors grow towards the edge of the gamut.

Set **Colour space** in the **Targets** card to what the content uses. **Auto (match signal)** picks BT.709 for SDR and P3 for HDR10 and Dolby Vision. See [Calibration settings](Calibration-Settings#targets).

![Colour charts after a ColorChecker series](images/calibration-color.png)

How to read the result:

- On the chromaticity chart, each square is a target. A measurement pulled towards white is under-saturated, one pushed outwards is over-saturated, and one moved around the gamut has the wrong hue.
- ΔE is the size of each error. Bars are green under 1, orange under 3 and red above.
- By default the colour ΔE is chroma only. Tick **Include luminance error (color)** in the **Analysis** card to see whether colours are also too bright or too dim.

If the average is already low, there may be nothing to gain from a colour calibration.

## Calibrating colour on an LG TV

LG Auto Cal runs in SDR, HDR10 and Dolby Vision, from the **Auto Cal** sub-tab of the Calibration tab. What it does for colour depends on the signal:

| Signal | Colour stage |
| --- | --- |
| **SDR** | Builds a 3D LUT and uploads it to the picture mode. The recommended method is [Matrix + Fine tune](LG-Auto-Cal#matrix--fine-tune), which corrects the LUT with colours measured through it. You can choose a larger profiling series instead, from 45 to 765 patches. |
| **HDR10** | Measures the 5-patch matrix series (white, red, green, blue and black) and uploads a 3D LUT built from it, then fine tunes it with colours measured on the TV. The HDR tone map is uploaded from a measurement of 100% white. |
| **Dolby Vision** | Measures black, white, red, green and blue and uploads the Dolby Vision configuration (peak, black level and primaries) to the active Dolby Vision picture mode. |

**Full Auto Cal** calibrates greyscale and then colour in one guided run, with optional before and after reports. To redo only the colour stage after greyscale, use **3D LUT only** (SDR and HDR10) or **DV Config** (Dolby Vision) under **Individual steps**.

See [LG Auto Cal](LG-Auto-Cal) for the full procedure and [LG TV control](LG-TV-Control) for connecting to the TV.

## Calibrating colour with a 3D LUT on other devices

If the signal passes through something that can apply a 3D LUT, such as madVR, a video processor or a LUT box:

1. Calibrate greyscale with the display's controls as far as you can.
2. On the **3D LUT** tab, click **Select Series...** and load a profiling series.
3. Click **Build 3D LUT**, choose the cube size (**17³** or **33³**) and click **Start Measurement**. TPGC measures the series and solves a corrective LUT. Nothing is sent to the display.
4. Save the LUT as `.cube`, `.3dl` or madVR `.3dlut` and load it into the device.
5. Check it: on the Calibration tab, select the LUT under **Correction LUT** and read the colour series again. Each patch is passed through the LUT before it is shown, as the device will do. Compare with a read taken with **None**.

With madTPG as the pattern generator, TPGC measures through madVR, and each LUT in the list offers **To madVR**, which loads it into madVR for you. See [madVR and madTPG](madVR-and-madTPG).

See [3D LUT](3D-LUT).

## Calibrating a computer monitor

A computer corrects colour with an ICC profile, which the operating system and colour-managed applications apply. The **Display Profiling** tab measures the monitor through the TPGC Pattern Generator, or through the TPGC Companion when the monitor belongs to another computer, and builds the profile from the readings. See [Display profiling](Display-Profiling) and [Companion and ICC Profile Loader](Companion-and-ICC-Profile-Loader).

To check a profile afterwards, read a colour series on the Calibration tab with **Profile handling** set to **None (no profile correction)**, then again with the system entry. See [Calibration settings](Calibration-Settings#profile-handling).

## Calibrating colour by hand

Most TVs and projectors have a colour management system (CMS) with controls for each primary and secondary, usually named hue, saturation and luminance (or brightness). TPGC shows the colour and measures it while you turn the controls with the remote.

1. Finish greyscale, and set the display's colour gamut option to the mode meant for calibration (often called Auto or Normal, as opposed to Wide or Native).
2. On the **Color** sub-tab, choose **ColorChecker Classic + primaries (30)** and click **Measure series**.
3. Click the thumbnail of the fully saturated red patch, then click **Measure continuously**. The reading panel and the chromaticity chart now update with every reading.
4. In the display's CMS, adjust red:
   - Hue moves the measurement around the gamut. Bring it onto the line from white to the target.
   - Saturation moves it towards or away from white. Bring it onto the target square.
   - Luminance changes the brightness. Tick **Include luminance error (color)** and adjust until the **Y** bar of the **xyY** bars sits at 100% and **ΔY** in the reading panel is near zero.
5. Click the green thumbnail. Continuous reading follows the selected patch, so there is no need to stop between colours. Repeat for blue, cyan, magenta and yellow, then click **Stop**.
6. Click **Measure series** to read the whole series again, and then read the saturation sweep.

Things to know:

- Adjusting at 100% saturation can make less saturated colours worse on some displays. Check the saturation sweep and the ColorChecker colours afterwards. If they got worse, adjust at 75% saturation instead: select a 75% patch in **Saturation sweep (24)** and use that with **Measure continuously**.
- A display cannot show colours outside its own gamut. If a primary cannot reach its target, bring the hue onto the line and leave the saturation at its best.
- A reading taken while you change patches is dropped, so wait for the next one before judging a new colour.
- Changing a colour's luminance by a lot affects white balance. Read greyscale again at the end.

## Step 3: Verify

Read **ColorChecker Classic + primaries (30)** and **Saturation sweep (24)** again and compare with the first reads. Every run is saved in the session. During a session the report holds the latest read of each series, so for a report with both the before and the after reads, open the session from **File > Sessions...** first: every saved run then becomes its own section of the report. See [Sessions and reports](Sessions-and-Reports#reports).

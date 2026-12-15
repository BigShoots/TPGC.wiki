# Calibration settings

Every setting in the left pane of the **Calibration** tab, card by card, followed by the **Measurement Options** window. For how to take measurements, see [Measuring with a meter](Measuring-with-a-Meter).

![Left pane of the Calibration tab](images/calibration-settings-pane.png)

Settings are saved as you change them. The button at the top right of the **Meter** card hides the meter fields and the **Targets** card, and shows a one-line summary of display type, signal, gamma and colour space in their place.

## Meter

| Setting | What it does |
| --- | --- |
| **Instrument** | The meter to use. **Look for meters** refreshes the list. **Simulated meter (no hardware)** is always offered. |
| **Display type** | The measurement mode or panel technology. The list starts with **Mode: Non-refresh display** and **Mode: Refresh display**, then the technologies in groups: **OLED and emissive**, **LCD** (by backlight and panel type), **Projector** and **Other**. Changing it returns **Meter profile** to **Auto** and sets the patch size the technology measures best at: 2% for QD-OLED, 10% for OLED, full field for LCD, projectors and the two modes. |
| **Meter profile** | The CCSS or CCMX correction applied to readings. **Auto** uses the display type's own correction and names it in the list, for example **Auto (... (built-in))**. **No correction** uses the meter's native response. The rest of the list is every profile in the library, tagged **[CCSS]** or **[CCMX]**, with your own marked **(custom)**. The drop-down has a filter box; start typing to narrow the list. Your own profiles are listed first. See [Meter profiles](Meter-Profiles). |
| **Open Editor** | Opens the **Meter Profiling** tab. |
| **Connect**, **Disconnect** | Start and end the meter session. The three lists above can only be changed while disconnected. |
| **Calibrate meter** | Shown for meters with a calibration of their own: the white tile for a spectrophotometer, a covered sensor for a Spyder. |

What the profile list offers depends on the meter:

- A spectrophotometer measures the spectrum itself, so the list is disabled and shows **Auto (Spectrophotometer native, no correction)**.
- A SpyderX can use matching CCMX profiles but not CCSS profiles, and **No correction** is unavailable. Its refresh handling is automatic, so a manual refresh rate is not supported.
- A CCMX made for another colorimeter is listed but cannot be selected.

## Pattern generator

The card names the generator that shows the patches. **Change...** opens **Devices > Pattern Generator...**. See [Pattern generators](Pattern-Generators).

### Profile handling

**Profile handling** appears when the generator is the TPGC Pattern Generator or the TPGC Companion. It decides how the generator treats the ICC profile of the display it draws on, for single readings and series.

| Choice | What happens to each patch |
| --- | --- |
| **Windows profile handling** | Windows applies the display's active profile, so readings go through it. On fullscreen HDR the generator applies the profile's MHC2 stage itself, because Windows skips it there. On a Mac the entry is named **ColorSync profile handling**, and on Linux **Compositor profile handling (KWin)**; the name follows the computer the patch window runs on. |
| **None (no profile correction)** | Patches go out exactly as sent, with no transform from the generator. |
| **Active profile cLUT** | The generator applies the B2A cLUT of the profile active on its display. |
| **Active profile matrix** | The generator applies the matrix and tone curves of the profile active on its display. |

Things to know:

- With **Active profile cLUT** or **Active profile matrix** on Windows in SDR, turn off the profile's system correction (MHC2) first or the correction lands twice. In HDR10 the generator sets the Windows MHC2 stage aside itself. On macOS, set the display to a neutral ColorSync profile first, for the same reason.
- Display Profiling always measures with no correction, whatever is chosen here, because a profile describes the bare display.
- While a **Correction LUT** is selected, the generator uses system profile handling until the LUT is set back to **None**.
- The setting cannot be changed while a measurement is running.

To check an ICC profile, read a series with **None (no profile correction)**, then again with the system entry or **Active profile cLUT**. See [Display profiling](Display-Profiling).

## Patches and timing

This card is shared with the 3D LUT, Display Profiling and Meter Profiling tabs. A change in one place applies everywhere.

| Setting | What it does |
| --- | --- |
| **Patch size** | The area of the measurement patch: a **2%**, **5%**, **10%**, **18%**, **25%**, **50%** or **75% window**, or **100% full field**. The APL choices keep the average picture level constant: **5% APL** and **10% APL** are that window on black, and **18%**, **25%** and **50% APL** are a 10% window on a grey surround. **Custom size** is a window of your own size on black. |
| **Custom size (%)** | Shown with **Custom size**: a window from 1 to 100% of the screen area. |
| **Pattern delay (s)** | Applies to measured series only; single and continuous reads skip it. With the TPGC Pattern Generator, the TPGC Companion or a PGenerator, the screen goes black for this long before each patch is shown. With other generators it is a wait after the patch appears. 0 to 120 seconds, 0 by default. |
| **Meter delay (s)** | The wait after the patch is on screen, before each reading. 0 to 30 seconds, 1 by default. Increase it for displays that settle slowly. |

OLED and many LCD TVs dim large bright areas, which is why the display type sets a small window for OLED panels.

## Targets

Targets decide what the readings are compared with.

| Setting | What it does |
| --- | --- |
| **Signal** | The signal mode you are measuring in: **SDR**, **HDR10**, **HLG** or **Dolby Vision**. It selects the series on offer and the code values patches are sent with. Changing it sets **Gamma / EOTF** to the curve of that signal. It does not switch the generator's output; do that in [Output signal](Output-Signal). |
| **Colour space** | **Auto (match signal)**, **BT.709**, **BT.2020**, **DCI-P3 / D65** or **DCI-P3 / DCI**. Auto is BT.709 for SDR, P3 for HDR10 and Dolby Vision, and BT.2020 for HLG. |
| **Gamma / EOTF** | The reference curve for greyscale: **BT.1886 (2.4)**, **Gamma 2.2**, **Gamma 2.4**, **ST 2084**, **sRGB** or **HLG**. The default is BT.1886 for SDR, ST 2084 for HDR10 and Dolby Vision, and HLG for HLG. |
| **Correction LUT** | Passes every measurement patch through a LUT before it is shown. See below. |
| **Custom white point** | Replaces the white point of the colour space with your own **x** and **y**. **Use measured** copies the chromaticity of the last reading into the boxes and turns the option on, so read white first. |
| **White (cd/m²)** | The peak luminance that anchors the top of the target curve. With **Measured** ticked it follows the white reading of each series. **Measure** shows white, reads it and keeps that value as a fixed target. You can also untick **Measured** and type a value. |
| **Black (cd/m²)** | The black level that anchors the bottom of the target curve, set the same way. |

With a PGenerator that is sending the selected signal, patch codes follow its range and bit depth. Otherwise SDR series are sent as 8-bit full range and HDR series as 10-bit limited range.

Changing a target redraws the charts of the readings already taken. Nothing is measured again.

### Correction LUT

The list holds **None** and every `.cube` and madVR `.3dlut` in the LUT library, newest first. The button beside it re-reads the library. With a LUT selected, every measurement patch goes through it before it is shown, the way a video processor would apply it, so you can check a solved LUT without loading it into the display: read a series with **None**, then read it again with the LUT.

LUTs are built and imported on the [3D LUT](3D-LUT) tab. Display Profiling sets the Correction LUT aside while it measures. The selection cannot be changed while a measurement is running.

### HDR targets

These appear when **Gamma / EOTF** is **ST 2084** and **Signal** is HDR10 or Dolby Vision.

| Setting | What it does |
| --- | --- |
| **HDR roll-off (BT.2390), mastering peak** | On by default. The PQ targets roll off towards the display's peak, as a tone-mapping display does, starting from the mastering peak in the box beside it (100 to 10000 cd/m², 1000 by default). Off, the targets clip at the peak. |
| **Diffuse white (cd/m²)** | The HDR reference white the PQ targets are scaled to, for greyscale, ColorChecker and saturation luminance. With **Auto** ticked it is the luminance of the 50% PQ patch as sent, about 92.25 cd/m² for 10-bit limited. Untick **Auto** to type a value: every PQ target is then scaled by your value over the automatic one. |

## Analysis

The **Analysis** card changes how readings are scored. It shows greyscale options on the **Greyscale** sub-tab and colour options on the **Color** sub-tab. Changing one rescores what is on the charts.

### Greyscale

| Option | What it does |
| --- | --- |
| **Grey ref** | How luminance counts in the greyscale ΔE. **Relative Y** normalises each patch to its own luminance, so only its colour is judged. **Absolute Y w/gamma** includes the target luminance of the curve, so gamma errors count. **Absolute Y w/o gamma** (default) moves the target to the measured luminance, so gamma errors are left out. |
| **Grey World** | **Off** (default), **Gray (0.15)** or **Near-black (0.05)**. The lower weights scale the reference white down so that luminance errors near black become visible in the ΔE. |
| **Grey ΔE** | The formula: **ΔE ITP** (default), **ΔE 76 (Luv)**, **ΔE 2000**, **ΔE 94**, **ΔE 76 (Lab)**, **ΔE CMC(1:1)** or **ΔE 2000 JND**. |
| **Separate luminance error (grey)** | Shown when **Grey ref** is **Absolute Y w/gamma**. Splits each ΔE bar into the colour-only error and a luminance cap. |
| **RGB bal** | **Absolute** (default) plots the L* difference per channel. **Perceptual** is the same, magnified up to 20 times near black and not at all at 100%. **Chromaticity** uses the linear RGB of the measured colour at unit luminance against the target white. |
| **Meter noise** | Draws the meter's repeatability (±2σ) as whiskers on the RGB balance chart. **Auto (meter model)** uses a typical figure for the connected meter family. **Measured** uses the spread of 4 or more consecutive reads of the same step where there are enough, and is never shown below the model. **Off** draws none. |

The reading panel and the chart read-out also say which channels are within noise at a step. A channel inside its whisker cannot be told apart from the meter's own scatter. To get measured noise for a step, select its thumbnail and run **Measure continuously** for a few readings. The note under the list says which model is in use or how many steps have a measured spread.

### Colour

| Option | What it does |
| --- | --- |
| **Color ΔE** | The formula: **ΔE 2000** (default), **ΔE 94**, **ΔE 76 (Lab)**, **ΔE 76 (Luv)**, **ΔE CMC(1:1)**, **ΔE 2000 JND** or **ΔE ITP**. |
| **Include luminance error (color)** | Off by default: each colour is compared at its measured luminance, so the ΔE is chroma only. On, luminance errors count too, and the ΔY rings are drawn on the chromaticity chart. |
| **Separate luminance error (color)** | Shown with the option above. Splits each ΔE bar into the colour-only error and a luminance cap. |

## Measurement Options

**Options > Measurement Options...** opens a separate window. The **Measurement options...** button above the thumbnails opens the same one. Every change is saved at once and used by the next run.

![Measurement Options window](images/measurement-options.png)

### Meter

| Setting | What it does |
| --- | --- |
| **Refresh rate** | The refresh-sync rate for refresh-type displays. **Match display (default)** uses the PGenerator's active mode, and lets the meter detect the rate when that is not known. **Auto (meter detects)** always leaves it to the meter. Or choose a fixed rate from 23.976 to 120 Hz. |
| **Observer** | **CIE 1931 2° (standard)**, **CIE 1964 10°**, **CIE 170-2 (2015) 2°** or **CIE 170-2 (2015) 10°**. Spectrophotometers only; colorimeters always use the standard observer. |
| **Disable i1 Display AIO mode** | Starts an i1 Display 3 family meter with its AIO mode switched off. Other meters ignore it. Off by default. |

A connected meter restarts with a new refresh rate, observer or AIO setting as soon as nothing is measuring.

### Low light handler

**Low light handler: longer meter integration for dark patches** is off by default. When it is on, a patch whose expected luminance is below the **Below (cd/m²)** value (5 by default) is read once with one of the meter's low-light integration modes, chosen under **Mode**: **Mode a**, **Mode aa** (default) or **Mode aaa**. It applies to colorimeters only, and the meter restarts when the mode changes.

The expected luminance of a patch is its target scaled by a fixed target white. Set **White (cd/m²)** in **Targets** to a fixed value (untick **Measured**) for the handler to work across a whole greyscale. While white follows the measurement, only patches with an absolute target or a target of zero can be recognised as dark.

### Pattern insertion

**Insert neutral patches between measurement patches** (on by default) shows a grey patch between measurements to keep an OLED's brightness limiter and panel temperature steady. There are two independent rules:

| Rule | Settings | Defaults |
| --- | --- | --- |
| **Every so often** | **Every, SDR (s)** and **Every, HDR (s)**: how often. **Duration (s)** and **Level (%)**: how long the patch stays up and its grey level. | On. Every 45 s in SDR and 5 s in HDR, for 5 s at 25%. |
| **After patches in SDR** / **After patches in HDR** | **Every N patches**, **Duration (s)** and **Level (%)**. | Off in SDR, on in HDR. After every patch, for 1 s at 10%. |

Inserted patches are full field.

### Stabilization pattern

**Keep a neutral patch on screen whenever no measurement patch is shown** (off by default) puts a neutral patch up when a run ends and after each reading, so the display stays at a steady load between reads. **Stimulus (%)** sets its level (25 by default) and **Patch size** its size (100% full field by default, with the same choices as the measurement patch).

**Only display the measurement patch while it is being read** changes what a click on a thumbnail does: the stabilization patch stays up, and the selected patch appears only while it is read.

### Notifications

**Beep when a measured series finishes** plays a short beep at the end of a series. The beep is played on Windows only.

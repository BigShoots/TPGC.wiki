# Display Profiling

The **Display Profiling** tab makes an ICC profile for a computer monitor, or a TV used as one. TPGC shows a set of patches, measures them with your meter, builds the profile with ArgyllCMS on this computer and checks how well it fits the readings. This page covers the settings, the run, and what you can do with a finished profile.

![The Display Profiling tab](images/display-profiling.png)

## What you need

- A meter connected on the **Calibration** tab. The **Display type** and **Meter profile** chosen there are used for profiling too. See [Measuring with a meter](Measuring-with-a-Meter).
- A pattern generator that TPGC drives, started in **Devices > Pattern Generator...**. To profile the display of this computer, use the built-in generator on that display. Manual mode cannot be used: a profile needs hundreds of patches.
- The ArgyllCMS tools, which the Windows installer includes.

A spectrometer has to read with the CIE 1931 2° observer. If another observer is selected, choose the standard one in **Options > Measurement Options...** and reconnect the meter.

## Step by step

The left side of the tab is a column of cards. Work down it from top to bottom.

### 1. Profile

| Setting | What it does |
| --- | --- |
| **Profile name** | The name of the profile and its file. A run does not start without one. |
| **Profile category** | The kind of profile and the signal it is measured in. See [Profile categories](#profile-categories). The **?** next to the list explains the selected category. |
| **Target response curve** | Shown for SDR categories when a calibration is included. **sRGB (Windows default)** suits a normal desktop. **Gamma 2.2** and **Gamma 2.4** are pure power curves; 2.4 is mainly for a dark room. **BT.1886** uses the measured black and white levels. |
| **Algorithm type** | The model ArgyllCMS fits. See [Algorithm types](#algorithm-types). |
| **B2A cLUT cube** | Shown for HDR categories with a cLUT algorithm: the grid of the HDR BToA table, **33³** or **65³** (the default). It does not change the MHC2 matrix or curves. |
| **Table resolution** | **Low**, **Medium**, **High** or **Ultra**. Choosing a patch preset also sets this: Small picks Medium, Medium and Large pick High. |
| **Measurement deviation (%)** | The meter noise ArgyllCMS should expect, from 0 to 5. Leave it blank for the ArgyllCMS default of 0.50. |
| **Calibration** | Whether the profile also corrects the display. See below. |

The **Calibration** choices are:

| Choice | Result |
| --- | --- |
| **Calibration with VCGT** | Calibration curves are stored in the profile's VCGT tag, which the operating system or a loader puts into the video card. In an MHC2 category the MHC2 tag does the correcting and the curves are stored as a VCGT as well. |
| **Calibration without VCGT** | The correction is built into the profile and no VCGT is written. In an MHC2 category the MHC2 tag corrects primaries, white and response. This is the default for the MHC2 categories. |
| **No calibration** | The profile describes the display as measured. In an MHC2 category the MHC2 transform stays identity. Use it for a display that is already calibrated internally. |

The line under the form says what the current combination will write.

**ICC format and CICP** is collapsed by default. **ICC profile version** is **Automatic (recommended)**, **ICC v2.2** or **ICC v4.4 with CICP**. Automatic writes v4.4 for the **HDR** category and v2.2 for the others. When the profile is v4.4, four more lists set its CICP code points: **Colour primaries**, **Transfer**, **Matrix coefficients** and **Signal range**. They default to BT.2020, ST 2084 PQ, Identity RGB and Full range for HDR categories, and BT.709, sRGB, Identity RGB and Full range for SDR.

### 2. Pattern generator

The card names the running generator. **Change...** opens the Pattern Generator window. See [Pattern generators](Pattern-Generators).

TPGC sends an SDR or HDR10 signal with each patch, at full range, to match the category. With the built-in generator, turn HDR on in Windows for that display before you profile an HDR category.

Profile builds measure the uncorrected display. For the length of the run TPGC sets the **Correction LUT** aside and the built-in generator stops applying the display's colour profile; both come back when the run ends. A correction that lives outside TPGC is your job to turn off first: an MHC2 calibration or 3D LUT on a PGenerator, in madVR or in the TV.

**Input-switch delay (s)** waits up to 300 seconds before the first patch, so you have time to switch the display's input.

### 3. Patches and timing

This card is shared with the other tabs: **Patch size**, **Custom size (%)**, **Pattern delay (s)** and **Meter delay (s)**. See [Calibration settings](Calibration-Settings).

### 4. Profiling test targets

**Preset** sets how many patches are measured. The presets depend on the algorithm family:

| Preset | cLUT algorithms | Matrix algorithms |
| --- | --- | --- |
| Small | 175 patches | 55 patches |
| Medium | 425 patches | 95 patches |
| Large | 1000 patches | 225 patches |

Each entry in the list shows its total and how many of the patches are neutral. An **HDR with MHC2** profile measures a few extra patches after the main set, and the totals in the list include them.

**Options** opens the details. Changing any of them switches the preset to Custom.

| Option | Range | Meaning |
| --- | --- | --- |
| **Total patches** | 34 to 11106 | Size of the whole set. |
| **White test patches** | 1 to 32 | Repeats of white. |
| **Black test patches** | 1 to 32 | Repeats of black. |
| **Grey / neutral axis steps** | 2 to 257 | Steps from black to white. The note beside it gives the final number of neutral patches. |
| **Single channel steps** | 0 to 129 | Steps of pure red, green and blue. |
| **Multidimensional cube steps** | 0 to 21 | A regular grid through the whole colour cube. 0 is off. |
| **Cube surface steps** | 0 to 21 | A grid on the outside faces of the cube. |
| **Body centered cubic steps** | 0 to 21 | A body-centred grid through the cube. |
| **Neutral axis concentration** | 0 to 100% | How strongly the remaining patches gather near grey. |
| **Dark region concentration** | 0 to 100% | How strongly they gather in dark colours. |
| **Generate good optimized points rather than fast** | on or off | Slower, better placement of the optimised patches. On by default. |
| **Optional device ICC / pre-conditioning profile** | None, or a stored profile | Uses an earlier profile of this display to place the patches. |
| **Auto-optimize from a 34-patch display pre-read** | on or off | Measures 34 patches first and places the rest where this display needs them. Only available when no pre-conditioning profile is chosen. The cLUT presets turn it on; the matrix presets turn it off. |

If the structured parts (white, black, grey, single channel and cubes) need more patches than **Total patches** allows, the summary tells you the minimum to set.

### 5. Meter

The card shows the connected meter with its **Display type** and **Meter profile**. Both are shared with the Calibration tab and can only be changed while the meter is disconnected.

**Pattern insertion** turns on the grey insertions for profiling reads, with the timing and levels set in **Options > Measurement Options...**. Low light and stabilization from Measurement Options apply to profiling reads as well.

### 6. Review and build

The summary lists the output, algorithm, ICC version, calibration, patch count and patch size. Check it, then:

1. Put the meter on the display, over the place the patches appear.
2. Click **Start profiling**. If the button is unavailable, the line under it says why.
3. If saved readings from the same display, meter, correction and patch setup exist, TPGC asks **Reuse previous test patch readings?** Choose the reuse button to measure only what is missing, **Start all new readings** to measure everything, or **Cancel**.
4. Wait while the patches are read. With the pre-read on, 34 patches are measured first, then the optimised set. The progress line counts the patches, and the **Readings** table and the charts fill in as the readings come back.
5. The button changes to **Building profile...** while ArgyllCMS builds and checks the profile. The progress line shows a time estimate for the build.

**Stop** ends the run. The finished profile appears at the top of **Profile history** with its check results.

**Rebuild last run** builds another profile from saved readings with the current algorithm and settings, without measuring anything. Use it to try another table resolution, algorithm or calibration choice. With no meter connected it uses the newest saved readings of the selected category.

## Profile history

Finished profiles are listed in the middle column with their date and contents, for example `HDR10 · cLUT · MHC2`. **Open folder** opens the folder that holds the files. Click a profile to load its check into the right side.

| Button | What it does |
| --- | --- |
| **Install & Apply** | On Windows, asks which display should get the profile and applies it with the TPGC ICC Profile Loader. On macOS, applies it to the display the built-in generator is running on. |
| **Fine tune** | Measures through the applied profile and writes a corrected copy. See [Fine tune](#fine-tune). |
| **Save as...** | Saves a copy of the `.icc` file where you choose. |
| **Self-check** | Shows the profile's saved check. |
| **3D LUT** | Converts the profile into a 65-point `.cube` in the 3D LUT library. A dialog then offers **View in 3D LUT Workspace** and **Save .cube...**. See [3D LUT](3D-LUT). |
| **Delete** | Deletes the profile together with its self-check, saved readings and `.ti3` file, after a confirmation. |

## Checking the result

When a profile is built, ArgyllCMS compares it with the readings it was built from. The right side of the tab shows that check for the selected profile.

The header gives a rating and five figures: **Average ΔE00**, **RMS ΔE00**, **Peak ΔE00**, **Median ΔE00** and **95th percentile**. The rating uses this scale:

| Rating | Average | RMS | Peak |
| --- | --- | --- | --- |
| Excellent | up to 1.0 | up to 1.5 | up to 4.0 |
| Good | up to 2.0 | up to 2.5 | up to 7.0 |
| Fair | up to 3.0 | up to 4.0 | up to 10.0 |
| Poor | over any Fair limit | | |

Four charts follow: **Largest profile-fit errors (ΔE00)**, **Fit distribution (% of patches at or below ΔE00)**, **Measured primaries and white (CIE 1931)** and the grey response against its target. Below them, three tabs list every patch by fit error (**Profile-fit errors**), the raw **Readings**, and the **Details** of the build.

These figures say how well the profile describes what was measured. They do not show what the display looks like with the profile in use. To check that, install the profile and measure a series on the **Calibration** tab with **Profile handling** set so the profile applies. See [Measuring with a meter](Measuring-with-a-Meter).

## Fine tune

**Fine tune** applies a profile, reads grey and colour patches through it, corrects it and checks again. It needs the built-in pattern generator running on the display the profile is for, and a connected meter. The profile must contain its own measurements and either a cLUT or an MHC2 tag, so a matrix profile without MHC2 cannot be fine-tuned.

1. Start the built-in generator on the target display and connect the meter.
2. Click **Fine tune** on the profile in **Profile history**.
3. The **Fine-tune progress** dialog lists the steps of each pass: apply the profile, read the grey ladder, read colour patches, compute corrections and update the profile, then evaluate convergence. A profile that tunes from grey reads alone skips the colour step.
4. The session runs up to four passes and stops earlier when improvement stops. **Hide** closes the dialog while the session carries on; **Show** on the banner in the history brings it back. **Cancel and close** stops after the current step.

TPGC keeps the best measured pass, also when you cancel. The result is saved as a new profile with a **fine-tuned** badge, and the original stays in the list. A report opens with the passes, the colour patches (the 24 ColorChecker Classic colours and the six gamut corners), the self-check before and after, and the grey error before with the predicted error after.

![Fine-tune progress dialog](images/display-profiling-fine-tune-progress.png)

While fine-tuning, the Correction LUT is set aside, as in a profile build. For a profile with an MHC2 tag the generator switches to fullscreen for the session and returns to its previous state afterwards.

### Closed-loop MHC2 refine

For a profile with both an MHC2 tag and a cLUT (an **HDR with MHC2** cLUT profile), **Fine tune** first asks for a **Fine-tune mode**:

- **Grey and colour loop** is the standard fine tune described above.
- **Closed-loop MHC2 refine** rebuilds the profile from its saved measurements, then applies a series of temporary profiles and measures peak drive and curve response through each before building the final profile.

The closed-loop mode needs the measurements saved with the profile. If they are missing, or the built-in generator or meter is not ready, the button is unavailable and the dialog says why. After each temporary profile is applied, TPGC reads a check patch repeatedly until the reading is stable before it measures. When the run completes, the refined profile is left applied to the display. If it is stopped or fails, the original profile is applied again.

## Profile categories

| Category | What it is | Where it works |
| --- | --- | --- |
| **SDR** | A conventional SDR display profile. It carries no system calibration, so an unmanaged desktop is not corrected. | Any ICC-aware software on Windows, macOS or Linux. |
| **HDR** | An HDR display profile without MHC2, for a compositor that applies the full BToA cLUT system-wide. | KDE Plasma 6.7 or later on Wayland with HDR enabled. For Windows, use **HDR with MHC2**. |
| **SDR with MHC2** | An SDR profile for Windows Advanced Color. With calibration, a measured matrix corrects primaries and white, and per-channel curves correct the response to the chosen target. | Windows 10 version 2004 or later, or KDE Plasma 6.5.3 or later on Wayland. Software that ignores MHC2 still gets the matrix or cLUT. |
| **HDR with MHC2** | An HDR profile for Windows Advanced Color, with a measured matrix and per-channel response curves in the MHC2 tag. With **No calibration** it keeps the measured luminance metadata only. | Windows with HDR on, or KDE Plasma 6.7 or later on Wayland with HDR enabled. Do not associate it through the legacy Color Management dialog. |

The MHC2 categories offer only the algorithms that keep matrix and tone-curve tags.

## Algorithm types

| Algorithm | Description |
| --- | --- |
| **XYZ cLUT + matrix (recommended)** | A detailed lookup table plus matrix and tone-curve tags, so software without cLUT support can still use the profile. |
| **XYZ cLUT only** | A lookup table with no matrix fallback. |
| **Lab cLUT only** | A Lab lookup table, mainly for compatibility testing. No matrix fallback. |
| **XYZ cLUT + debug matrix** | A lookup table with a debug matrix, for comparing matrix and cLUT behaviour. Not for production use with MHC2. |
| **Shaper + matrix** | Separate curves for red, green and blue plus a 3x3 matrix. Compact and widely compatible; good for displays whose channels behave independently. |
| **Matrix only** | A 3x3 matrix with identity curves. Only meaningful when the signal path is already linear. |
| **Single shaper + matrix** | One shared curve plus a matrix. Keeps neutral balance but cannot model different per-channel responses. |
| **Gamma + matrix** | One gamma value per channel plus a matrix. Smaller and less flexible than full curves. |
| **Single gamma + matrix** | One shared gamma value plus a matrix. Only for displays with a plain shared response. |

The first four are the cLUT family and use the larger patch presets. Changing between families changes the preset list.

To keep a profile loaded and switch between profiles outside TPGC, see [Companion and ICC Profile Loader](Companion-and-ICC-Profile-Loader).

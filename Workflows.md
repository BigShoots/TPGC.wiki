# Workflows

Step-by-step guides for the common jobs, from a first measurement to a full LG Auto Cal. Each one lists the steps in order and links to the page with the details.

All of them assume TPGC is installed and the meter is plugged in. See [Installation](Installation).

## Take a first measurement

Checks that the meter, the pattern generator and the display work together. The display here is one connected to the computer running TPGC.

1. Choose **Devices > Pattern Generator...**. Leave **Generator** on **TPGC Pattern Generator**, choose the **Display** to measure and click **Start**.

   ![The Pattern Generator window with the built-in generator running](images/generator-builtin.png)

2. Click one of the **Test patch** colours. A patch window opens on that display. Move it to where the meter will sit, or tick **Cover the whole display** before starting to fill the screen.
3. On the **Calibration** tab, in the **Meter** card, click **Look for meters**, choose the meter under **Instrument** and the panel type under **Display type**, then click **Connect**.
4. Place the meter on the patch.
5. In **Targets**, set **Signal**, **Colour space** and **Gamma / EOTF** to what you are calibrating to. For SDR video that is **SDR**, **Auto (match signal)** and **BT.1886 (2.4)**.
6. On the **Greyscale** sub-tab, leave the series on **Greyscale 21 point** and click **Measure series**.

   ![The Calibration tab after a greyscale series](images/calibration-greyscale.png)

7. On the **Color** sub-tab, click **Measure series** to read **ColorChecker Classic + primaries (30)**.

The line above the charts gives white, black, contrast, average gamma and the average and highest ΔE. With no meter to hand, choose **Simulated meter (no hardware)** in step 3 to see how the app behaves.

Details: [Pattern generators](Pattern-Generators), [Measuring with a meter](Measuring-with-a-Meter), [Calibration settings](Calibration-Settings).

## Set the basic picture controls

Sets Brightness, Contrast, colour and picture size with test patterns before any measuring.

1. Open the **Patterns** tab. With the built-in generator, choose the **Display** the patterns should appear on.
2. Click **Black Clipping** and set the display's Brightness control so the bars above black are just visible.
3. Click **White Clipping** and lower Contrast until the bars below white are distinct.
4. Click **Overscan** and turn off overscan on the display so the whole frame is visible.
5. Click the pattern again, or **Stop**, to clear it.

![The Patterns tab](images/patterns.png)

Details: [Diagnostic patterns](Diagnostic-Patterns).

## Calibrate greyscale by hand

For any display with white balance controls. TPGC shows a patch and reads it continuously while you adjust the display with its remote.

1. Take a first measurement as above, so you know where the display starts.
2. On the **Greyscale** sub-tab, choose **Greyscale 2 point** and click **Measure series**.
3. Click the high patch thumbnail, then **Measure continuously**. Adjust the display's gain (high) controls for red, green and blue until the three balance bars sit at 100.
4. Click the low patch thumbnail. The readings follow it. Adjust the offset (low) controls the same way.
5. Go back to the high patch and check it. The two ends affect each other, so repeat until both hold.
6. Click **Stop**, choose **Greyscale 21 point** and click **Measure series** to check the whole range.
7. If the display has a multi-point white balance, select each thumbnail in turn with **Measure continuously** running and adjust that point.

Details: [Measuring with a meter](Measuring-with-a-Meter#greyscale-series), [Calibrating colour](Calibrating-Colour#calibrating-colour-by-hand) for the colour controls.

## Auto-calibrate an LG TV

Calibrates greyscale and colour into one of the TV's picture modes. The computer is connected to the TV by HDMI and both are on the same network.

1. Connect the TV by HDMI, start the **TPGC Pattern Generator** on it and connect the meter, as in the first measurement.
2. Choose **Devices > LG TV...**. Click **Find**, pick the TV under **Found** and click **Connect**. Accept the request on the TV, or use **Pair With PIN** if the TV asks for one.
3. On the **Calibration** tab, set **Signal** in **Targets** to the signal you are calibrating: SDR, HDR10 or Dolby Vision. For HDR10, turn HDR on in Windows for the TV first.
4. Open the **Auto Cal** sub-tab and click **Full Auto Cal**.

   ![The Auto Cal sub-tab](images/calibration-autocal.png)

5. Work through the wizard: panel type and meter profile, the picture mode to calibrate into, an optional **Measure Pre-Cal**, the use case and gamma target, **Reset**, the 100% luminance step (SDR), then **Start**.

   ![The workflow step of the wizard](images/autocal-wizard-workflow.png)

6. Leave the meter in place while the stages run.
7. On the results screen, click **Generate Post-Cal Report** for a before and after report, and **Apply to All Inputs** if the other HDMI inputs should use the same calibration.

Repeat from step 3 for each signal you watch. The TV keeps separate picture modes for SDR, HDR10 and Dolby Vision.

Details: [LG TV control](LG-TV-Control), [LG Auto Cal](LG-Auto-Cal).

## Calibrate an LG TV with its own pattern generator

Uses the generator inside the TV, so no HDMI source is needed. A video clip played from a USB stick puts the TV into the right signal.

1. Choose **Devices > Pattern Generator...** and set **Generator** to **LG TV (internal)**. Connect to the TV in the **LG TV connection** card. This generator has no **Start** button: once the TV is connected, it shows the patches.

   ![The LG TV (internal) settings with the Picture mode clips card](images/generator-lg-internal.png)

2. Put a USB stick in the computer and click **Copy clips to a USB stick...** in the **Picture mode clips** card. The clips can also be [downloaded from GitHub](Picture-Mode-Clips#downloading-the-clips-from-github).
3. Move the stick to the TV. Play the clip for the signal you are calibrating, turn on repeat, and choose the picture mode to calibrate while it plays.
4. Set **Signal** on the **Calibration** tab to match the clip, then measure a series or start Auto Cal. TPGC shows a reminder naming the clip. Click **Continue** once it is playing.

   ![The reminder to play the HDR10 clip](images/picture-mode-reminder.png)

Details: [Picture mode clips](Picture-Mode-Clips), [Pattern generators](Pattern-Generators#lg-tv-internal).

## Build a 3D LUT for a video processor or LUT box

Measures the display and solves a correction LUT that you load into another device.

1. Connect the meter and start a pattern generator. Set the **Targets** on the **Calibration** tab.
2. Calibrate greyscale with the display's own controls as far as they go.
3. On the **3D LUT** tab, click **Select Series...**, choose a method and click **Load Series**.
4. Click **Build 3D LUT**, choose the **Cube size** and click **Start Measurement**.
5. When the solve finishes, download the LUT as `.cube` or `.3dl` and load it into the device.
6. To check it, choose the LUT under **Correction LUT** on the **Calibration** tab and measure the greyscale and colour series again.

![The 3D LUT tab](images/lut-page.png)

Details: [3D LUT](3D-LUT), [Calibrating colour](Calibrating-Colour).

## Build a 3D LUT for madVR

Measures through madVR on a home theatre PC and loads the finished LUT into it.

1. On the madVR PC, run madTPG, turn on **LAN Access** in the madVR tray menu and put the madTPG window on the display.
2. In TPGC, choose **Devices > Pattern Generator...**, set **Generator** to **madTPG**, enter the PC's address and click **Start**.
3. Build the LUT on the **3D LUT** tab as in the previous workflow.
4. Tick **Keep sent LUTs in madVR settings** to make it permanent, then click **To madVR** on the LUT's row under **Solved LUTs**.

Details: [madVR and madTPG](madVR-and-madTPG).

## Create an ICC profile for a monitor

Builds a profile for a computer monitor and applies it in Windows.

1. Start the **TPGC Pattern Generator** on the monitor and connect the meter on the **Calibration** tab.
2. On the **Display Profiling** tab, type a **Profile name** and choose the **Profile category**. For an HDR category, turn HDR on in Windows for that monitor first.
3. Leave **Algorithm type** and the **Preset** under **Profiling test targets** on their defaults for a first profile.
4. Put the meter on the patch area and click **Start profiling**. TPGC measures with no correction applied, then ArgyllCMS builds and checks the profile.
5. The profile appears at the top of **Profile history** with its check results. Click **Install & Apply** and choose the display.
6. To check it, go to the **Calibration** tab and measure a greyscale and a colour series with **Profile handling** on **Windows profile handling**.

![The Display Profiling tab](images/display-profiling.png)

Details: [Display profiling](Display-Profiling), [Calibration settings](Calibration-Settings#profile-handling), [Companion and ICC Profile Loader](Companion-and-ICC-Profile-Loader).

## Measure a display on another computer

Shows the patches on a second computer while the meter stays connected to the first.

1. Install TPGC on the other computer with the **TPGC Companion** component, and open **TPGC Companion** from its Start menu. Choose the display and note the address it shows.
2. On the computer with the meter, choose **Devices > Pattern Generator...**, set **Generator** to **TPGC Companion**, type that address and click **Start**.

   ![The TPGC Companion settings](images/generator-companion.png)

3. The first time, type the six-digit code from the Companion window and click **Pair**.
4. Measure as usual. Every patch appears on the other computer's display.

Details: [Companion and ICC Profile Loader](Companion-and-ICC-Profile-Loader).

## Use a PGenerator as the source

Drives a Raspberry Pi running PGenerator, which can send SDR, HDR10, HLG and Dolby Vision over HDMI.

1. Choose **Devices > Pattern Generator...** and set **Generator** to **PGenerator**. Click **Find** or type the Pi's address, then click **Start**.
2. Choose **Devices > Output Signal...** and set the signal mode, colour format, bit depth and HDR metadata the Pi should send.
3. On the **Calibration** tab, set **Signal** in **Targets** to match, then measure.

Details: [Pattern generators](Pattern-Generators#pgenerator), [Output signal](Output-Signal).

## Add a meter profile for your display

A colorimeter reads more accurately with a spectral correction (CCSS) made for the display's panel type.

1. On the **Meter Profiling** tab, search the list for your display or its panel technology.
2. Select a profile and click **Use for measurements**.
3. If you have a file from elsewhere, use the **Import** card: **Browse...** to the `.ccss`, `.ccmx`, `.edr`, `.ti3` or spectral `.csv` file, give it a **Profile name**, choose the **Technology** and click **Import**.
4. Reconnect the meter on the **Calibration** tab. The status line under the buttons shows the correction in use.

![The Meter Profiling tab](images/meter-profiling.png)

With a spectrophotometer you can measure your own correction in the **Create profile** card.

Details: [Meter profiles](Meter-Profiles).

## Save results and make a report

1. When TPGC starts, the **Calibration session** card offers **Continue this session** or **Start new session**. Start a new one for each display or sitting.
2. Measure. Every finished series is saved as a run in the session.
3. Click **Generate report...** under the charts, tick the series to include, choose **HTML** or **PDF** and click **Generate...**.

   ![The Generate Measurement Report window](images/report-dialog.png)

4. Choose **File > Sessions...** to open, rename or delete earlier runs.

Details: [Sessions and reports](Sessions-and-Reports).

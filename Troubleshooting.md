# Troubleshooting

This page lists the messages and problems you are most likely to meet, grouped by area, with the cause and the fix for each. If nothing here helps, see [Reporting a problem](#reporting-a-problem) at the end.

## Installing

**"This TPGC installer requires x64 Windows."**
The installer only runs on 64-bit Intel or AMD Windows.

**"Argyll USB driver setup could not start or was cancelled."**
The driver setup needs administrator approval, and the prompt was declined or did not appear. Run it later from **Start > TPGC > Install Argyll USB Drivers**. When it finishes, unplug and reconnect the meter, then press **Look for meters** on the **Calibration** tab.

**Preferences shows "Missing from this installation" for the patch generator or the ArgyllCMS tools.**
Part of the installation is gone. Run the TPGC installer again. Your settings and data are kept. See [Preferences and updates](Preferences-and-Updates#files).

## Meter

**"No meter was found. Plug in a colorimeter or spectrometer and press Look for meters."**
TPGC did not see a meter on USB.

1. Check the cable, then press **Look for meters** on the **Calibration** tab.
2. Close any other calibration program that may be holding the meter.
3. If the meter is an i1Pro 2, an EFI ES-2000 or a similar instrument, install the Argyll USB drivers from **Start > TPGC > Install Argyll USB Drivers** and reconnect it. USB HID meters such as the i1Display Pro use the driver built into Windows and need nothing extra.

To try the app with no hardware, choose **Use simulated meter**.

**"The measurement tools are missing from this installation."**
The ArgyllCMS tools were not found. Reinstall TPGC.

**"The meter is in use by another program."**
Another calibration program has the meter open. Close it, then press **Connect** again.

**"The meter was not found. Check that it is connected."**
The meter was listed but did not answer when TPGC tried to open it. Reconnect it, press **Look for meters**, then **Connect**.

**"The meter does not support the requested mode."**
The chosen **Display type** or a measurement option is one this meter cannot do. Pick another **Display type** on the **Calibration** tab and connect again.

**"Meter communication failed while starting." or "The meter did not become ready in time."**
The meter did not complete its start-up. Unplug it, plug it in again and press **Connect**.

**"Meter setup did not complete. Re-seat the spectrometer on its tile, then aim it at the screen and try again."**
A spectrometer has to calibrate on its white tile before it can read. Place it flat on the tile when TPGC asks, continue, and move it to the screen only when the prompt says the calibration is complete.

**"The meter reading timed out; the meter session was closed so it can be started cleanly."**
A reading never came back, so TPGC closed the meter. Press **Connect** and repeat the reading.

**"The meter link dropped ... times in the last ... minutes."**
The USB connection keeps dropping. Check the cable, use a port on the computer in place of an unpowered hub, or use a powered hub.

**"Profiles are built with the CIE 1931 2° observer."**
A spectrometer was connected with another observer selected. Choose the standard observer in **Options > Measurement Options...**, then disconnect and connect the meter again.

## Pattern generator

**"Start a pattern generator in Devices, Pattern Generator first."**
No generator is running, so there is nothing to show patches. Open **Devices > Pattern Generator...**, choose one and start it. See [Pattern generators](Pattern-Generators).

**"The patch window program is missing from this installation. Reinstall TPGC."**
The built-in generator's program is not in the installation folder. Run the installer again.

**The Pattern Generator window shows "Not responding".**
The patch window has stopped answering. Stop the generator and start it again.

**"The selected ICC correction is not ready."**
**Profile handling** on the **Calibration** tab is set to **Active profile cLUT** or **Active profile matrix**, and the profile active on the generator's display cannot supply that correction. The message ends with the likely cause:

- With **Active profile cLUT**, the active profile needs a B2A cLUT. Make a cLUT profile active on that display, or switch to **Active profile matrix** for a matrix profile.
- With **Active profile matrix**, the active profile needs a matrix and tone curves. Make an ICC profile active on that display.

If you do not want the generator to apply a profile itself, set **Profile handling** back to **Windows profile handling** or **None (no profile correction)**.

**HDR10 patches look like SDR, or read far too dark.**
The built-in generator sends HDR10 only when HDR is already on for that display. The Pattern Generator window shows **HDR off** or **HDR on** with the display's peak, and the Live Information panel (F9) shows the **Signal mode**. Turn on HDR for the display in the Windows display settings, then restart the generator.

**"The built-in patch generator shows SDR and HDR10 patches only."**
HLG or Dolby Vision is selected as the signal mode. Choose SDR or HDR10, or use a generator that supports the mode you need.

**"The patch generator did not report the installed profile as active with a ready transform on a hardware overlay."**
An HDR profile was applied but the patch window was not in the state needed to measure through it. Keep the patch window fullscreen on the target display and try again.

**TPGC Companion: "The TPGC Companion closed the connection." or the status shows "TPGC Companion is not responding".**
The Companion on the other computer stopped or the network dropped. Check that TPGC Companion is still started there and that both computers are on the same network, then connect again with the address the Companion shows. See [Companion and ICC Profile Loader](Companion-and-ICC-Profile-Loader).

**PGenerator: "The device at ... answered, but not like a PGenerator. Check the address."**
The address belongs to another device. Enter the address of the PGenerator.

**PGenerator: "Waiting for the PGenerator at ... to answer again."**
The PGenerator is restarting or has left the network. Check that it is powered and connected. The settings unlock when it answers.

**PGenerator: "... sent signal settings this application cannot read. Update the device software."**
TPGC could not read the settings the PGenerator reported. Update the PGenerator's software.

**madTPG: "madTPG could not show the patch (is madVR installed and madTPG's window open?)"**
Start madTPG on the computer connected to the display, turn on LAN Access in the madVR tray menu, and make the madTPG window fullscreen. See [madVR and madTPG](madVR-and-madTPG).

**madTPG: "madTPG shows SDR and HDR10 patches only; switch the signal mode."**
Choose SDR or HDR10 as the signal mode.

**"Manual mode is for short checks."**
A display profile needs hundreds of patches, so Display Profiling does not run in manual mode. Choose a generator that TPGC drives.

## LG TV

**"Unable to connect to LG WebOS TV at ... on ws://3000 or wss://3001."**
The TV did not answer on the network.

1. Check that the TV is on and on the same network as the computer.
2. Check the address, or press **Find** to search for the TV.

**"This TV asks for PIN pairing. Use Pair With PIN."**
The TV will not accept the plain prompt. Click **Pair With PIN**, then type the 4 to 8 digit PIN the TV shows and click **Submit**.

**"Pairing prompt was shown on the TV but was not accepted in time."**
Nobody accepted the prompt on the TV. Click **Connect** again and accept it with the TV remote.

**"LG TV is not paired. Connect / Pair first."**
A picture control or calibration step needs a paired connection. Open **Devices > LG TV...** and connect. See [LG TV control](LG-TV-Control).

**A TV that used to connect now refuses.**
The saved pairing may no longer be valid. Click **Forget Pairing** to remove the saved key, then pair again.

**The TV has to be paired again after moving to another computer.**
Pairing keys are never written to a backup, so a TV is paired once on each computer.

**"LG calibration mode is not mapped for picture mode '...'. Switch to Cinema, Expert, Filmmaker, or Game."**
Calibration works in those picture modes only. Change the picture mode on the TV and start again.

**"The TV's pattern generator cannot hold a constant average picture level. Use a window size instead."**
An APL patch size is selected with the TV's internal generator. Choose a plain window size under **Patch size**.

**"The picture mode clips are missing from this installation."**
The clips that put the TV into a signal mode for its internal generator were not installed. Reinstall TPGC. See [Picture mode clips](Picture-Mode-Clips).

## LG Auto Cal

**"No usable meter reading at ...: check meter alignment."**
The meter returned nothing usable for a step. Check that it is flat on the screen over the patch and still connected, then run again.

**"Meter returned an unusable all-zero reading at ..."**
The meter read no light. Check that it is aimed at the patch, awake and still connected.

**"The active TV input changed or could not be confirmed. No scoped calibration write was started."**
The TV's input changed during the run, or TPGC could not confirm it. Nothing was written. Put the TV back on the input you are calibrating and start again.

**"The connected TV compatibility signature differs from the frozen calibration job."**
The TV connected now is not the one the calibration was started for. Connect the right TV and start a new run.

See [LG Auto Cal](LG-Auto-Cal) for the full procedure.

## Display profiling

**Start profiling is unavailable.**
The line under the button gives the reason: no generator running, manual mode selected, no meter connected, the wrong observer, or too few patches for the chosen options.

**"Increase total patches to at least ..."**
The white, black, grey, single channel and cube settings under **Options** need more patches than **Total patches** allows. Raise **Total patches** to the number shown, or lower the step counts.

**"ArgyllCMS was not found."**
The tools that build profiles are missing. Reinstall TPGC.

**"MHC2 profiles require a profile model with matrix and tone-curve fallback tags."**
An MHC2 category is selected with an algorithm that has no matrix tags. Choose **XYZ cLUT + matrix (recommended)** or one of the matrix algorithms.

**"The measured response could not be inverted cleanly, so the calibration curves were left at identity."**
TPGC could not derive calibration curves from the readings, so the profile was built without them. Check the meter position and measure again.

**Install & Apply is unavailable: "The TPGC ICC Profile Loader is missing from this installation."**
Reinstall TPGC to restore the loader.

**"Windows did not report any active displays."**
Windows returned no display to install the profile to. Check that the display is connected and enabled in the Windows display settings.

**Fine tune is unavailable.**
Fine tune needs the built-in pattern generator running on the display the profile is for, and a connected meter. Point at the button to see which one is missing. A matrix profile without MHC2 cannot be fine-tuned. See [Display profiling](Display-Profiling#fine-tune).

## Settings, data and updates

**"The settings could not be saved: ..."**
TPGC could not write to its data folder. Check that the disk is not full and that the folder is not read-only. **File > Open Data Folder** opens it.

**"This file is not a TPGC backup."**
**Import Settings and Data** only reads `.tpgcbackup` files made by **Export Settings and Data**.

**"This backup was made by a newer TPGC. Update TPGC to import it."**
Update TPGC, then import again.

**"Calibration in progress. Finish or stop the current calibration before closing TPGC."**
TPGC does not close during a calibration. Stop the run or let it finish.

**An update does not install.**
See [Preferences and updates](Preferences-and-Updates#when-an-update-does-not-install).

## Reporting a problem

1. Reproduce the problem if you can, and note the exact message TPGC showed.
2. Choose **File > Save Diagnostic Bundle...** and save the zip.
3. Open an issue at [github.com/BigShoots/TPGC/issues](https://github.com/BigShoots/TPGC/issues). Describe what you did, what you expected and what happened, and attach the zip.

![The File menu](images/file-menu.png)

The bundle holds the TPGC version, details of your operating system, your settings files and any logs. It does not contain TV pairing keys, sessions or profiles. Your settings do include the network addresses of your devices, so look through the zip first if that matters to you.

Include the meter model, the pattern generator in use and, for TV problems, the TV model and year. A screenshot of the window showing the message helps.

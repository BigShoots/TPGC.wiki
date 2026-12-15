# madVR and madTPG

[madVR](https://madvr.com/) is a video renderer for Windows home theatre PCs. It can correct a display with a 3D LUT, and it includes **madTPG**, a test pattern generator that shows patches through madVR's own processing. This page covers using madTPG as TPGC's pattern generator and moving 3D LUTs between TPGC and madVR.

With madTPG as the generator, the meter stays on the computer running TPGC, TPGC tells madTPG which patch to show, and the measurement goes through madVR's real output: its levels, dithering and HDR handling. With this you can:

- measure a display as the madVR PC drives it,
- build a 3D LUT for madVR and load it into madVR from TPGC,
- try a 3D LUT on the display before you load it into madVR.

madTPG shows SDR and HDR10 patches. HLG and Dolby Vision are not available through it.

## Setting up

On the madVR PC:

1. Make sure madVR is installed.
2. Run **madTPG** (`madTPG.exe` in the madVR folder).
3. In the madVR tray menu, turn on **LAN Access**.
4. Move the madTPG window to the display you want to measure.

In TPGC:

1. Open **Devices > Pattern Generator...** and choose **madTPG** in the **Generator** list.
2. Enter the madVR PC's IP address or host name in **Address**. Use `127.0.0.1` when madTPG runs on the same computer as TPGC.
3. Press **Start**.

![The madTPG settings in the Pattern Generator window](images/generator-madtpg.png)

Once connected, the status line shows the madVR version and the PC's output levels: 16 to 235 for TV levels or 0 to 255 for PC levels. madVR maps the patches to those levels itself.

**Fullscreen** and **Window** switch the madTPG window on the PC from TPGC. Patches are drawn in madTPG's own window, so make it full screen on the display being measured. The **Patch size** in the **Patches and timing** card sets the size of the patch and its background, as it does for the other generators.

For HDR10 patches, TPGC asks madTPG to switch to HDR and sends it the HDR metadata of the measurement. To send the test swatches in HDR, tick **Send as HDR10 (madVR switches the display)** in the **Test patch** card.

## Measuring through madVR

With madTPG running, every reading and series in TPGC is shown by madTPG. While TPGC shows patches, madVR's own 3D LUT is switched off, so you measure the display without it.

To see what a 3D LUT does, select it as the **Correction LUT** in the **Targets** card on the Calibration tab. TPGC then passes every patch through that LUT before madTPG shows it.

| Correction LUT | What is measured |
| --- | --- |
| **None** | The display through madVR, with no 3D LUT. |
| A LUT from the library | The display with that LUT applied by TPGC. A madVR file in the library is listed with **madVR:** before its name. |

To check a LUT, read a greyscale and a colour series with **None**, then again with the LUT selected, and compare. See [Measuring with a meter](Measuring-with-a-Meter) and [Calibration settings](Calibration-Settings).

## Building a 3D LUT for madVR

1. Connect madTPG as above, with the madTPG window full screen on the display.
2. Set the display type, meter profile and targets on the Calibration tab. See [Calibration settings](Calibration-Settings).
3. On the **3D LUT** tab, measure the display and build the LUT. See [3D LUT](3D-LUT).

The finished LUT is kept in the LUT library and appears under **Solved LUTs**.

## Sending a 3D LUT to madVR

While madTPG is the pattern generator, each row under **Solved LUTs** on the 3D LUT tab has a **To madVR** button.

1. In the **madVR** card, tick **Keep sent LUTs in madVR settings** to make the LUT permanent. Otherwise madVR uses it only for this madTPG session.
2. Press **To madVR** on the LUT.

TPGC converts a `.cube` to madVR's `.3dlut` format first, then loads it into the madVR slot for the LUT's gamut: BT.709, BT.2020 or DCI-P3. An HDR LUT is loaded as the HDR 3D LUT of that slot. The status line confirms the slot, for example that the LUT was loaded as BT.709 and saved.

You can also press **.3dlut** on a LUT to save it as a madVR file and load it in madVR's settings by hand.

An HDR `.cube` is converted for madVR only when it was made from an ICC profile (its name starts with `icc_`). For any other HDR `.cube`, the **.3dlut** button is disabled and **To madVR** is not offered.

## Importing a madVR LUT

**Import madVR .3dlut...** in the **LUT Tools** card on the 3D LUT tab adds an existing madVR LUT to the library. You can then view it, or select it as the **Correction LUT** to measure what it does with any pattern generator.

## Problems

| Problem | Try |
| --- | --- |
| TPGC cannot connect to madTPG | Check that madTPG is running, that **LAN Access** is on in the madVR tray menu, and that the PC's firewall allows madTPG on your network. |
| **madTPG could not show the patch** | Check that madVR is installed and the madTPG window is open. |
| **madTPG shows SDR and HDR10 patches only; switch the signal mode** | Set **Signal** in the Targets card to SDR or HDR10. |
| **madTPG disconnected.** | Check that madTPG is still running, then press **Start** again. |
| **Start madTPG as the pattern generator to send LUTs to madVR.** | Start the madTPG generator in the Pattern Generator window, then press **To madVR** again. |
| **madVR did not take the LUT** | The rest of the message gives the reason. Check that madTPG is still connected. |

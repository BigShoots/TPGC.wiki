# LG TV control

TPGC can connect to an LG webOS TV over your network. This page covers finding and pairing the TV, switching picture modes, changing picture settings from the computer, calibration mode, and the history of calibrations TPGC has uploaded.

The same connection is used by [LG Auto Cal](LG-Auto-Cal) and by the TV's internal pattern generator (see [Picture mode clips](Picture-Mode-Clips)).

## Before you start

- The TV and the computer must be on the same network.
- The TV must be switched on.

## Opening the LG TV window

Choose **Devices > LG TV...**. The window has four cards: **LG TV connection**, **TV**, **Display Control** and **Calibration History**. The **TV** and **Display Control** cards appear once the TV is connected.

![The LG TV window with a connected TV](images/lg-tv.png)

The **LG TV connection** card also appears on the **Auto Cal** sub-tab of the **Calibration** tab, and in **Devices > Pattern Generator...** when the generator is **LG TV (internal)**. All three show the same connection.

## Finding and pairing the TV

1. Click **Find**. TPGC searches the local network and lists what it finds under **Found**. Choose a TV to copy its address into **Address**. If nothing is found, type the TV's IP address into **Address** (for example `192.168.1.50`).
2. Click **Connect**. The TV shows a connection request. Accept it with the remote.
3. If the TV asks for PIN pairing instead, click **Pair With PIN**. The TV shows a PIN. Type it under **PIN shown on the TV** (4 to 8 digits) and click **Submit**.

TPGC saves the pairing key. Later connections reuse it and the TV does not ask again. TVs with a saved key are marked "saved pairing" in the **Found** list.

When TPGC starts and no TV has been paired yet, it searches the network once on its own. If it finds an LG TV, an **LG TV detected** card offers **Pair With PIN** and **Not Now**. **Not Now** hides the card and TPGC does not offer that TV again.

### The status badge

The badge beside the card title shows where the connection stands:

| Badge | Meaning |
| --- | --- |
| **Needs IP** | No address yet. Use **Find** or type one. |
| **Ready to Pair** | An address is entered but no pairing key is saved for it. |
| **Paired** | A pairing key is saved. **Connect** uses it. |
| **Pairing** | TPGC is asking the TV to show a PIN. |
| **Enter PIN** | Type the PIN the TV is showing. |
| **Connected** | The TV is connected. |

The small line under the buttons lists the TV name, model, software version, where the address came from, and whether the connection used a saved pairing.

### Disconnecting and forgetting

- **Disconnect** closes the connection and keeps the pairing key.
- **Forget Pairing** asks for confirmation, then deletes the saved key for the TV at the address shown. If that TV is connected it is disconnected first. The next connection asks on the TV again.

## The TV card

The **TV** card shows what the TV reports: **Model**, **Software**, **Current input**, **Signal** (SDR, HDR10 or HLG, or Dolby Vision) and the current **Picture mode**. **Read again** reads all of it from the TV again.

### Changing the picture mode

Choose a mode from the **Picture mode** list. The list follows the signal the TV is showing, so with an HDR10 signal you see the HDR modes, and with Dolby Vision the DV modes. Which modes are listed depends on the TV model.

TPGC counts a change only once the TV reports the new mode back. If the TV stays on another mode, the error line says which one. Older TVs that cannot report their picture mode accept the change without confirming it. TPGC then asks you to check the mode on the TV.

### Calibration mode

The **Calibration mode** tick box puts the TV into its calibration mode for the current picture mode, or takes it out again. Auto Cal does this for you, so you rarely need it. While calibration mode is on, **Reset Picture Mode** and **Apply to All Inputs** are refused. Untick it first.

## Display Control

**Display Control** shows the picture settings of the current input and picture mode as a grid of sliders and lists. Change a value and TPGC writes it to the TV and reads it back. A value the TV refuses goes back to what the TV last reported.

![Display Control grid](images/lg-display-control.png)

The grid starts from this list of controls:

| Group | Controls |
| --- | --- |
| Levels | Brightness, Contrast, Black Level / Range, Black Level Adjust, the panel light, Peak Brightness |
| Colour | Colour, Colour Depth, Tint, Gamma, Colour Temperature, Colour Gamut |
| Sharpness | Sharpness, H Sharpness, V Sharpness, Super Resolution |
| Processing | Energy Saving, Dynamic Contrast, HDR Dynamic Tone Mapping, Dynamic Colour, Local Dimming, Noise Reduction, MPEG Noise Reduction, Smooth Gradation, Real Cinema, Eye Comfort Mode |
| Motion | Black Frame Insertion, TruMotion Mode, De-Judder, De-Blur |

The TV's three panel light settings (Backlight, OLED Light and OLED Pixel Brightness) are shown as one control, named **OLED Pixel Brightness** on OLED TVs and **Panel brightness** on others.

Which controls you can use depends on the TV model, its software, the signal and the picture mode. TPGC ships with a database of what each LG platform supports and uses it to decide the type and range of each control. A control the TV does not offer in the current mode is greyed out with the reason under it.

The buttons at the top of the card:

- **Refresh Settings** reads the values from the TV again.
- **Reset Picture Mode** restores the TV's default picture settings for the current mode on this input: brightness, contrast, panel light, colour, sharpness, gamma, the white balance menu and the other picture controls. Calibration data uploaded to the TV (1D and 3D LUTs) is not wiped. TPGC asks before it does this.
- **Remove Calibration** restores the factory calibration data of the current SDR picture mode.
- **Apply to All Inputs** copies the current picture mode's settings to the same mode on every other input. What those inputs held for that mode is overwritten and cannot be restored, and the TV does not report which inputs changed. TPGC asks before it does this. Some TV generations do not support it, and TPGC says so.

### TV verification

The **TV verification** panel at the bottom of the card checks what this TV supports.

- **Verify this TV** is a read-only scan of the settings the TV offers in the current input and picture mode. It changes nothing. When it finishes, a summary appears, and **Setting evidence and API names** lists each setting with what was found. Do not change the input or picture mode while it runs, or the scan stops.
- **Test panel-light write + restore** becomes available after a complete scan. It changes the panel brightness by one step, reads it back, restores the original value and checks it again. TPGC asks before it runs. If the original value cannot be confirmed afterwards, the message tells you to check it in the TV menu.

## Calibration History

Every final calibration that Auto Cal uploads is kept under **Calibration History**, in three groups: **1D LUTs**, **3D LUTs** and **DV Configs**. Each entry shows what made it (Greyscale Auto Cal, Full Auto Cal, Tone Mapping Shadow Fix, 3D LUT or Dolby Vision configuration), the date, signal, picture mode, TV model and, where it applies, the calibrated peak.

![Calibration History](images/lg-calibration-history.png)

| Button | What it does |
| --- | --- |
| **Reupload** | Writes the saved calibration to its picture mode again. |
| **Fine tune** (3D LUTs) | Makes a saved LUT more accurate. See [below](#fine-tuning-a-3d-lut). |
| **Download** | Saves the entry to a file: a 3D LUT as `.cube`, a 1D LUT as JSON (with its 3D LUT as a second `.cube` file when it has one), a Dolby Vision configuration as JSON. |
| **✕** | Removes the entry from the history. The TV keeps whatever it holds. |

**Refresh** reads the list again.

### Reuploading a calibration

1. Connect to the TV.
2. Set your pattern generator to the signal the entry was made for (SDR, HDR10 or Dolby Vision).
3. Click **Reupload** and confirm.

The TV enters calibration mode for the upload and leaves it afterwards, also when the upload fails. Whatever that picture mode holds now is replaced.

What is sent depends on the entry:

- A 3D LUT entry sends the 3D LUT.
- A 1D LUT entry sends the 1D curve. If the entry holds a 3D LUT as well, that is sent first. For HDR10 entries with a saved peak, the curve is sent as the HDR tone map at that peak.
- A DV Config entry sends the Dolby Vision configuration.

TPGC refuses a reupload, and sends nothing, in these cases:

- A 1D LUT entry while a PGenerator is sending a different signal from the one the entry was made for.
- A DV Config entry unless a PGenerator is connected with its Dolby Vision **Map mode** set to Relative. See [Output Signal](Output-Signal).

### Fine tuning a 3D LUT

Fine tune loads a saved 3D LUT on the TV, measures colours through it, corrects what is still off and measures again. Auto Cal already does this when you choose [Matrix + Fine tune](LG-Auto-Cal#matrix--fine-tune).

1. Set the signal and picture mode the LUT was made for.
2. Click **Fine tune** on the LUT and confirm. The LUT on the TV is replaced.
3. Progress shows at the top of the history, with a **Stop** button. It usually takes 5 to 20 minutes in SDR and 15 to 25 minutes in HDR10.

## Other places the TV connection is used

- [LG Auto Cal](LG-Auto-Cal) calibrates greyscale and colour through this connection.
- With **LG TV (internal)** chosen in **Devices > Pattern Generator...**, connecting to the TV makes the TV its own pattern generator. See [Picture mode clips](Picture-Mode-Clips) and [Pattern generators](Pattern-Generators).

If the TV is not found or will not pair, see [Troubleshooting](Troubleshooting).

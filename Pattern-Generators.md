# Pattern generators

A pattern generator puts the measurement patches on the display. This page explains the six generators TPGC can use, what each one needs, and how the signal (SDR, HDR10 and so on) is set for each.

## Choosing a generator

Open **Devices > Pattern Generator...** (Ctrl+G), or click the generator name in the status bar. On the Calibration tab, **Change...** in the **Pattern generator** card opens the same window.

![The Pattern Generator window](images/generator-builtin.png)

Pick a generator in the **Generator** list at the top. The cards below it change to match.

| Generator | Where the patches appear | Signals | What you need |
| --- | --- | --- | --- |
| **TPGC Pattern Generator** | A display connected to this computer. | SDR, HDR10 | Nothing extra. It is installed with TPGC. |
| **TPGC Companion** | A display connected to another computer on your network. | SDR, HDR10 | TPGC installed on the other computer, running as TPGC Companion. |
| **PGenerator** | The display on a PGenerator's HDMI output. | SDR, HDR10, HLG, Dolby Vision | A PGenerator (a Raspberry Pi pattern generator) on your network. |
| **madTPG** | The madTPG window on a madVR computer. | SDR, HDR10 | madVR, with madTPG running and LAN access on. |
| **LG TV (internal)** | The TV draws them itself. No video connection is needed. | Whatever the TV is playing | A compatible LG TV on your network, and the picture mode clips on a USB stick. |
| **Manual mode** | Your own disc, player or hardware generator. | Whatever your source sends | A source that can show the patches TPGC asks for. |

Only one generator runs at a time. Press **Stop** on the running one before you start another. While a generator is running, its address and display settings are locked.

## Starting and stopping

1. Choose the generator and fill in its card (a display or an address).
2. Press **Start**. The line beside the buttons shows the progress, then what the generator is connected to.
3. Press **Stop** when you are done. TPGC also stops the generator when you close it.

**Save settings** on a generator's card stores the address or display without starting it. Starting a generator saves its settings too, and TPGC selects the same generator the next time it opens.

If a generator cannot start, the reason appears in red under the buttons.

## Patches and timing

The **Patches and timing** card is the same for every generator. These values are used by every measured series, and they are saved as you change them.

| Setting | What it does |
| --- | --- |
| **Patch size** | The area of the screen the measurement patch covers. The APL presets keep the average picture level of the frame constant: 5 and 10 % are a window on black, 18 % and up are a 10 % window on a grey surround set for each patch. |
| **Custom size (%)** | Shown when the patch size is the custom one. A window from 1 to 100 % of the screen area, on black. |
| **Pattern delay (s)** | Used by measured series only. With the TPGC Pattern Generator, TPGC Companion and PGenerator, the screen goes black for this long before each patch. With the other generators it is a wait after the patch appears. |
| **Meter delay (s)** | A wait after the patch is on screen, before each reading. |

The same settings are in **Options > Measurement Options...**. See [Measuring with a meter](Measuring-with-a-Meter).

## Test patch

Once a generator is running, use the **Test patch** card to check that patches reach the display before you bring out the meter.

- The colour swatches show white, red, green, blue, cyan, magenta, yellow and black.
- **Grey level** and **Show grey** show a grey from 0 to 100 % in 5 % steps.
- **Window size** sets how much of the screen the test patch covers, from 1 to 100 %.
- **Clear pattern** takes the test patch off the screen. The generator stays connected.
- The check box at the bottom sends the test patches as HDR. Its wording changes with the generator, and tells you what that generator needs for HDR.

In HDR, a swatch is sent as the same fraction of the 10-bit code range, so white is the top of the signal.

## How the signal is set

For a measurement, you choose the signal in the **Targets** card on the Calibration tab: **Signal** offers SDR, HDR10, HLG and Dolby Vision. See [Calibration settings](Calibration-Settings). What happens next depends on the generator:

| Generator | What sets the signal on the display |
| --- | --- |
| TPGC Pattern Generator, TPGC Companion | The operating system. Turn HDR on for that display in its display settings before you measure HDR10. HLG and Dolby Vision patches are refused. |
| PGenerator | TPGC. A run in another signal mode switches the PGenerator's output first, which restarts its renderer. You can also set the output by hand in [Output signal](Output-Signal). |
| madTPG | madVR. TPGC asks madTPG to switch to HDR for HDR10 patches and sends the HDR metadata. HLG and Dolby Vision patches are refused. |
| LG TV (internal) | The TV. It draws the patches in whatever signal and picture mode it is in, so you play a clip of the right kind first. |
| Manual mode | You. Set your source to the signal and level range of the series. TPGC cannot check either. |

## TPGC Pattern Generator

This computer shows the patches on a display you choose. Use it for a monitor, or for a TV or projector connected to the computer.

| Setting | What it does |
| --- | --- |
| **Display** | The display the patches appear on. A display other than the main one is preselected when there is one. **Refresh** reads the list again after you connect or disconnect a display. |
| **Cover the whole display** | On: a borderless full-screen window. Each patch is drawn at the patch size set for the measurement, on black, or as a constant-APL pattern. Off: a movable window that each patch fills. Place it under the meter. |

After **Start**, the status line shows the display the generator is running on, whether HDR is on with the display's peak, and the output bit depth.

Whether the display's ICC profile is applied to the patches is set by **Profile handling** in the **Pattern generator** card on the Calibration tab. See [Calibration settings](Calibration-Settings).

## TPGC Companion

Another computer on your network shows the patches on its own display. The meter stays connected to the computer running TPGC. Type the address the Companion shows into **Address** and press **Start**. The first time, TPGC asks for the six-digit code the Companion shows.

**Cover the whole display** works as it does for the TPGC Pattern Generator. Setting up, pairing and problems are covered in [Companion and ICC Profile Loader](Companion-and-ICC-Profile-Loader).

## PGenerator

A PGenerator on your network shows the patches on its HDMI output. This is the generator that can output every signal mode, with full control of the HDMI format.

1. Type the PGenerator's IP address or host name in **Address**, or press **Find**. Find asks the local network for PGenerators and lists the ones that answer under **Found**. Choosing one fills in the address.
2. Press **Start**. The status line shows the device name, its software version, the resolution, and the signal mode and bit depth it is sending.

If Find reports **None found. Type the address instead.**, enter the address by hand. A PGenerator also answers to the name `pgenerator.local`.

**Output signal settings...** opens the Output Signal window, where you set the resolution, signal mode, bit depth, colour format, range and HDR metadata. See [Output signal](Output-Signal).

While a PGenerator is running, the HDR check box in **Test patch** shows the mode its output is in and cannot be changed there. Test patches never switch the output.

When the connected PGenerator has a newer software version, a badge appears in the status bar. See the [Interface tour](Interface-Tour#status-bar).

## madTPG

madTPG is the test pattern generator of the madVR video renderer. Patches shown through it pass through madVR's own processing. Enter the address of the computer running madTPG, or `127.0.0.1` when madTPG runs on this computer. The full setup, and sending 3D LUTs to madVR, are in [madVR and madTPG](madVR-and-madTPG).

## LG TV (internal)

The pattern generator inside the TV shows the patches. Nothing comes over HDMI.

This generator has no **Start** or **Stop** button. With **LG TV (internal)** selected and no other generator running, connect to the TV in the **LG TV connection** card and the TV becomes the pattern generator. **Disconnect** switches its pattern off. Pairing with the TV is described in [LG TV control](LG-TV-Control).

The TV draws its patches over whatever it is playing, and uses that content's signal and picture mode. Before you measure, play the clip for the signal you are calibrating from a USB stick in the TV, on repeat, and choose the picture mode to calibrate while it plays. **Copy clips to a USB stick...** in the **Picture mode clips** card puts the clips on a stick, and TPGC reminds you which clip to play when a calibration starts. See [Picture mode clips](Picture-Mode-Clips).

Two limits apply:

- The TV cannot hold a constant average picture level. Use a window patch size, not an APL preset.
- On the Patterns tab the TV draws boxes only, so the diagnostic patterns are simplified. See [Diagnostic patterns](Diagnostic-Patterns).

## Manual mode

Use manual mode when the patches come from a source TPGC cannot drive: a test disc, a media player, a USB stick in the TV or a hardware generator.

1. Set your source to the signal you will measure (SDR, HDR10, HLG or Dolby Vision) and to the same level range as the series.
2. Choose **Manual mode** and press **Start**.
3. Start a reading or a series on the Calibration tab. Before each reading, a bar under the menu names the patch to show.
4. Put that patch on screen from your source, then press **Patch is on screen** (or Enter). TPGC takes the reading and asks for the next patch. **Stop** ends the measurement.

![A patch request in manual mode](images/manual-mode-patch-request.png)

Each request has a colour swatch (approximate), a name such as **Grey 50%** or **Red 100%**, the code values TPGC would send with their bit depth and range, and the layout, for example **10% window on black** or **Full field**. For discs, the same patch is also given as 8-bit video levels (16 to 235). A patch that is already on screen is not asked for again.

Manual mode suits greyscale and colour checks of up to about 30 patches. 3D LUT profiling and LG Auto Cal need hundreds of patches, so use a generator TPGC drives for those.

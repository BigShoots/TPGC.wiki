# Picture mode clips

The picture mode clips are six short video files that put an LG TV into a known signal and picture mode. You need them only when the TV's own pattern generator, **LG TV (internal)**, shows the patches. This page explains why, which clip to play, where to download the clips, and how to get them onto a USB stick.

## Why the TV's generator needs a clip

With **LG TV (internal)** selected in **Devices > Pattern Generator...**, TPGC asks the TV to draw the patches itself, over the network. No video cable is involved and nothing is sent over HDMI.

The TV's generator draws over whatever the TV is playing, and it takes its signal and picture mode from that. If the TV is playing an SDR source, the patches are SDR and the TV uses its SDR picture mode. To calibrate an HDR10 or Dolby Vision picture mode, the TV must be playing HDR10 or Dolby Vision video while TPGC measures.

The clips provide that video. Each one is black with dim moving text, and the patches are drawn over it. A clip runs for 30 minutes. Turn on repeat in the TV's player so that a long calibration does not outlast it.

TPGC asks for a clip only with this generator.

## The six clips

| File | Signal it puts the TV in | Play it for |
| --- | --- | --- |
| `1 SDR (BT.709).mp4` | SDR | SDR picture modes |
| `2 HDR10 (1000 nits).mp4` | HDR10, 1000 cd/m² mastering peak in the metadata | HDR10 picture modes |
| `3 HDR10 (4000 nits).mp4` | HDR10, 4000 cd/m² mastering peak in the metadata | HDR10 picture modes |
| `4 HLG.mp4` | HLG | HLG picture modes |
| `5 Dolby Vision (profile 5).mp4` | Dolby Vision | Dolby Vision picture modes |
| `6 Dolby Vision (profile 8.1).mp4` | Dolby Vision | Dolby Vision picture modes, if the TV does not switch to Dolby Vision with clip 5 |

The two HDR10 clips differ only in the mastering peak they signal. For a run on the **Calibration** tab, TPGC suggests the one closer to the mastering peak entered beside **HDR roll-off (BT.2390), mastering peak** under **Targets**. For a run started on the **3D LUT** tab it suggests the 1000 cd/m² clip.

The clips are installed with TPGC, in the `ModeClips` folder next to the application.

## Downloading the clips from GitHub

You can also get the clips without TPGC, for example to put them on a stick from another computer:

- [TPGC-picture-mode-clips.zip](https://github.com/BigShoots/TPGC/releases/download/v0.5.0/TPGC-picture-mode-clips.zip) holds all six clips (about 36 MB). It is one of the files of the [TPGC 0.5.0 release](https://github.com/BigShoots/TPGC/releases/tag/v0.5.0).
- The [ModeClips folder](https://github.com/BigShoots/TPGC/tree/main/src/Tpgc.App/ModeClips) of the repository has the six files one by one. Open a file and use the download button at the top right of the page.

Extract the zip and copy the `.mp4` files to a USB stick. Keep the file names, because TPGC refers to the clips by name.

## Copying the clips to a USB stick

1. Plug a USB stick into the computer.
2. Choose **Devices > Pattern Generator...** and select **LG TV (internal)** as the **Generator**.
3. In the **Picture mode clips** card, click **Copy clips to a USB stick...**.
4. Choose the USB stick in the folder dialog.

TPGC copies all six clips into a folder named `TPGC picture mode clips` on the stick and shows the name of each file as it goes. Clips that are already on the stick at the same size are skipped. When it has finished, eject the stick before you unplug it.

![Picture mode clips card in the Pattern Generator window](images/generator-lg-internal.png)

The same button is on the reminder dialog described below.

## Using a clip

1. Plug the stick into the TV.
2. On the TV, open the clip for the signal you want to calibrate from the stick, and turn on **Repeat** in the player.
3. While it plays, choose the picture mode to calibrate in the TV's picture settings, for example Filmmaker Mode or Cinema. The TV keeps separate picture modes for each signal, so the mode you choose here is the one the calibration goes into.
4. In TPGC, connect to the TV in the **LG TV connection** card of the Pattern Generator window. There is no **Start** button for this generator: once the TV is connected it becomes the pattern generator, and **Disconnect** switches its pattern off.
5. Set the same signal under **Targets** on the **Calibration** tab, then measure or calibrate as usual.
6. Leave the clip playing until TPGC has finished.

For HDR10 and Dolby Vision test patches in the Pattern Generator window, tick **Send 10-bit codes (play the HDR10 or Dolby Vision picture mode clip on the TV first)**.

## The reminder dialog

When you start a reading, a measurement series, an Auto Cal stage or a 3D LUT build with the TV's generator, TPGC first shows a dialog titled **Put the TV in SDR** (or HDR10, HLG or Dolby Vision, following the signal you are measuring).

![Reminder dialog for an HDR10 run](images/picture-mode-reminder.png)

The dialog names the clip to play and repeats the steps above. For Dolby Vision it also names the other Dolby Vision clip to try if the TV does not switch. If the TV is connected, a line at the bottom says what the TV reports now, for example HDR video in picture mode Filmmaker Mode, so you can check it against what you intend to calibrate.

| Button | What it does |
| --- | --- |
| **Continue** | Starts the run. |
| **Cancel** | Closes the dialog. Nothing is measured. |
| **Copy clips to a USB stick...** | Copies the clips, as above. The dialog stays open until the copy has finished. |

TPGC shows the reminder once for each clip while the same TV connection is the generator. After you have confirmed the HDR10 clip, for example, later HDR10 runs start straight away.

## If the TV is in the wrong signal

When a measurement series starts, TPGC compares the signal the TV reports with the signal of the series. If they differ, the series does not start, and the message tells you which signal the TV is in and which one the series needs. Play the right clip on the TV, or change the signal on the **Calibration** tab.

See [LG TV control](LG-TV-Control) for connecting to the TV, [LG Auto Cal](LG-Auto-Cal) for calibrating it, and [Pattern generators](Pattern-Generators) for the other generators.

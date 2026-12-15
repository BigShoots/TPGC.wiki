# Output signal

The Output Signal window sets what a PGenerator sends over HDMI: resolution, signal mode, bit depth, colour format, colorimetry, range, and the HDR or Dolby Vision metadata. It applies to the **PGenerator** generator only.

Open it with **Devices > Output Signal...**, or with **Output signal settings...** on the PGenerator card of the Pattern Generator window.

## With other generators

The window holds one note until a PGenerator is running:

| Generator in use | What sets the output |
| --- | --- |
| None | Start a PGenerator in **Devices > Pattern Generator...** to set its output here. |
| TPGC Pattern Generator, TPGC Companion, madTPG, Manual mode | The operating system of the computer driving the display: resolution and refresh rate in its display settings, HDR with the Windows HDR switch. |
| LG TV (internal) | The TV's own generator draws over the TV's input, so the signal is whatever the source connected to the TV sends. |

See [Pattern generators](Pattern-Generators#how-the-signal-is-set).

## Changing the output

1. Start the PGenerator in the Pattern Generator window. The Output Signal window reads its current settings.
2. Change what you need. **Settings changed** appears beside the **Apply & Restart** button.
3. Press **Apply & Restart**. TPGC sends every setting together and the PGenerator restarts its renderer, which takes a few seconds. The display goes black for a moment.

Nothing is sent until you press **Apply & Restart**. After a signal mode change, the TV may need its picture mode set again.

If a measurement is running when you press Apply, TPGC asks first, because a restart would change the signal under the reading. **Stop & Apply** stops the measurement, lets the meter finish the reading it started, then applies. **Cancel** leaves everything as it is.

## Display Settings

| Setting | Choices | Notes |
| --- | --- | --- |
| **Resolution** | The modes the display reports | Shown as size and refresh rate, for example `1920x1080 @ 60 Hz`. Where two timings differ only in sync polarity, the label adds `(pvsync)` or `(nvsync)`. |
| **Signal mode** | SDR, HDR10 (PQ), HLG, Dolby Vision | Only the modes the display accepts are listed. The HDR Metadata or Dolby Vision card appears to match. |
| **Bit depth** | 8-bit, 10-bit, 12-bit | Only the depths the display and the HDMI link can carry at the chosen resolution are offered. |
| **Color format** | RGB, YCbCr 4:4:4, YCbCr 4:2:2 | Limited in the same way. YCbCr 4:2:2 is offered at 10-bit only. |
| **Colorimetry** | BT.709, BT.2020 | |
| **Range** | Default, Limited, Full | The labels show the code values for the chosen bit depth, for example **Limited (64-940)** at 10-bit. YCbCr is always sent in limited range, so Full is not offered with it. |

Choosing a signal mode sets the values that mode needs:

| Signal mode | Set for you |
| --- | --- |
| SDR | 8-bit RGB, BT.709 |
| HDR10 (PQ) | 10-bit, BT.2020, EOTF ST.2084 (PQ), primaries DCI-P3 / D65 |
| HLG | 10-bit, BT.2020, EOTF HLG, primaries BT.2020 / D65 |
| Dolby Vision | The format of the chosen transport, BT.2020 |

For SDR, HDR10 and HLG, TPGC then restores the bit depth, colour format, range and colorimetry you last used in that mode, as far as the display offers them.

Two buttons sit beside the card title:

- **Reload** reads the settings from the PGenerator again and discards your unapplied changes.
- **Defaults** loads SDR, 8-bit RGB, BT.709, Full range at 1920x1080 60 Hz (or 59.94 Hz), with the HDR metadata at 1000 / 0.005 nits, MaxCLL 1000 and MaxFALL 400. Press **Apply & Restart** to use them.

## HDR Metadata

This card appears when the signal mode is HDR10 or HLG. It sets the values sent to the display in the HDR infoframe.

| Setting | Choices or range | Notes |
| --- | --- | --- |
| **EOTF** | SDR Gamma, HDR Gamma, ST.2084 (PQ), HLG | Set for you when you choose the signal mode. |
| **Primaries** | Custom / BT.709, BT.2020 / D65, DCI-P3 / D65, DCI-P3 / DCI | The mastering display's primaries. |
| **Max luma (nits)** | 0 to 10000 | Mastering display peak. It is also the PQ target peak. |
| **Min luma (nits)** | 0 to 100 | Mastering display black. |
| **MaxCLL** | 0 to 10000 | Maximum content light level. |
| **MaxFALL** | 0 to 10000 | Maximum frame-average light level. |

Many TVs choose their tone mapping from these values, so your measurements change when you change them. Use the values your calibration target calls for.

## Dolby Vision

This card appears when the signal mode is Dolby Vision. The signal mode is listed only when the display declares Dolby Vision and the PGenerator can send it.

| Setting | Choices | Notes |
| --- | --- | --- |
| **Transport** | **Standard (RGB 8-bit tunnel)**, **Low Latency (YCbCr 4:2:2 12-bit)** | The transport fixes the colour format, bit depth and range. Standard is RGB at full range, 8-bit or 10-bit. Low Latency is YCbCr 4:2:2, 12-bit, limited range. |
| **Map mode** | **Relative (Calibration)**, **Absolute (Mastering)** | Use Relative for calibrating. |
| **Max luma (nits)**, **Min luma (nits)**, **MaxCLL**, **MaxFALL** | | As for HDR10. |

When the display's EDID has a Dolby Vision block, a panel under the settings shows the display's peak and black level. When you choose Dolby Vision while Max and Min luma are still at 1000 and 0.005, TPGC fills them in from the display. **Use display peak & black** does the same at any time.

The panel also warns you when:

- the display declares no Low Latency Dolby Vision and you chose Low Latency, or it declares Low Latency only and you chose Standard,
- **Max luma** is not the display's peak. Calibrate with the peak. A different value tests the display's tone mapping, and in Low Latency, codes above the peak are clipped.

In Dolby Vision, **Resolution** lists only the modes that fit within the display's HDMI bandwidth.

## Changes made elsewhere

The PGenerator's output can change outside this window: from its own web page, from another computer, or when a TPGC run switches the signal mode. While the window is open, TPGC reads the settings again every few seconds.

- If you have no unapplied changes, the window shows the new settings, with the note **Read again: the output was changed outside this window.**
- If you have unapplied changes, they are kept. **Apply & Restart** replaces the PGenerator's new settings with yours, and **Reload** shows what the PGenerator has now.

## If the PGenerator stops answering

TPGC checks every few seconds that the PGenerator still answers. After two missed checks, a **PGenerator offline** panel covers the window and the settings are locked. Check that the PGenerator is powered and on the network. When it answers again, the panel goes away and the settings are read again.

## Checking what is sent

The **Live Information** panel (F9) lists the PGenerator's resolution, signal mode, bit depth, format, colorimetry, range and HDR metadata as last read from the device. See the [Interface tour](Interface-Tour#live-information-panel).

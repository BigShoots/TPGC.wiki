# Diagnostic patterns

The **Patterns** tab has test images and videos for setting a display's basic picture controls by eye, before you measure or calibrate. You can also add your own images and videos.

![The Patterns tab](images/patterns.png)

## Showing a pattern

Each tile shows a small preview of its pattern. Click a tile to put the pattern on the display. Click it again, or press **Stop**, to clear it. The box under the tiles explains what to look for in the pattern you chose.

**Now showing** names the pattern that is up. While a pattern is showing, a **Showing** bar with its own **Stop** button also appears under the menu on every tab, so you can clear the pattern from anywhere.

A measurement patch replaces a diagnostic pattern: when a reading starts, the pattern is taken down so the meter cannot read it.

## Where the pattern appears

The pattern generator in use decides how a pattern is shown. The line under the introduction on the tab tells you which case applies.

| Pattern generator | How patterns are shown |
| --- | --- |
| **PGenerator** | The PGenerator shows them on its HDMI output, in its current signal mode. |
| **LG TV (internal)** | The TV draws them over its input, in the mode the TV is in. The TV draws boxes only, so the patterns are simplified, Overscan is not available, and the videos and your own files cannot be shown. |
| Any other, or none | This computer shows them full screen, in SDR, on the display you pick in the **Display** list. Press Escape or click the pattern to close it. |

See [Pattern generators](Pattern-Generators).

## The patterns

| Group | Pattern | Use it to set |
| --- | --- | --- |
| **Brightness** | Black Clipping (test image and AVS video) | Black level. Adjust Brightness until the darkest bars are barely visible and the field stays black. |
| **Contrast** | White Clipping (test image and AVS video), APL Clipping (AVS video) | White level. Lower Contrast if the bars just below white blend into the field or change colour. |
| **Color** | Color Bars (test image), Flashing Color Bars (AVS video) | Color and Tint. View the bars through a blue filter or with the display's blue-only mode. |
| **Gradation** | Gray Ramp | Banding and neutral grey. The ramp should be smooth, and the eleven steps under it should all be neutral grey. |
| **Picture size** | Overscan (test image), Sharpness & Overscan (AVS video) | Overscan and sharpness. The outer white frame should be fully visible on every side. |

Tiles marked **Test image** are still images. Tiles marked **AVS video · SDR** are short looping videos from the AVS HD 709 calibration disc.

### Black Clipping

On a full-range signal the field is code 0. On a limited-range signal reference black is code 16: adjust Brightness until the first bars above 16 are barely visible and the field stays black.

In the AVS video, set Brightness so the bars from 17 up flash and the bars below video black do not.

### White Clipping

On a full-range signal the field is code 255. On a limited-range signal reference white is code 235: lower Contrast if the bars just below reference white blend into the field.

In the AVS video, the bars up to 234 should flash. **APL Clipping** checks black and white clipping while an average picture level load is on screen.

### Color Bars

75% colour bars with a PLUGE strip below. Through a blue filter, or with the display's blue-only mode, the outer bars and the matching bands below them should look the same. Set Color and Tint until they match. In **Flashing Color Bars**, the flashing boxes should disappear into the bars.

### Gray Ramp

A smooth ramp from black to white above eleven steps. The ramp should have no bands, colour tints or steps.

### Overscan

Frames at the edge of the picture and at 2.5% and 5% in from it, with corner marks and a centre cross. The outer white frame should be fully visible on every side when overscan is off and the picture is not scaled. If it is cut off, turn off overscan on the display (Just Scan, Screen Fit or similar). **Sharpness & Overscan** also checks that edges have no artificial sharpening halos.

## Clipping patterns in HDR10

With a PGenerator, the two clipping images change when its signal mode is HDR10. The previews on the tiles change with them.

- **Black Clipping** shows bars just above black, labelled with their 10-bit code. Every bar should be visible, the lowest only just. Raise Brightness until they all show, then lower it until the first bar is barely visible.
- **White Clipping** shows bars on a peak-white field, labelled in cd/m². The brightest bar you can still tell from the field is where the display stops resolving highlights.

With the LG TV's own generator, the simplified box versions of the two patterns use HDR10 levels when the TV reports an HDR10 signal.

The AVS HD 709 videos are SDR content. With a PGenerator in an HDR mode their tiles are greyed out: switch **Signal mode** to SDR in [Output signal](Output-Signal) and apply to play them.

## Your patterns

Under **Your patterns**, **Add images or videos…** adds your own files. You can choose several at once.

| Kind | Accepted files | Size limit |
| --- | --- | --- |
| Images | PNG, JPEG, BMP, PPM, GIF | 64 MB |
| Videos | MP4, M4V, MOV, WEBM, MKV, AVI, HEVC, H.264, TS, M2TS | 512 MB |

An **Adding files** box lists each file with its own progress.

1. If there are videos among the files, choose **Limited (16-235)** or **Full (0-255)** beside each one. This is the range of the frames prepared from the video. Limited suits most video.
2. Press **Upload**. With images only, the files are added at once.
3. A file that fails does not stop the others. Its row says why.

A video is not played as a video. TPGC prepares its first 3 seconds as a frame sequence, 8 frames a second, and plays that in a loop. Preparing the frames needs ffmpeg on this computer. If it is not installed, the video's row tells you; install ffmpeg (for example `winget install ffmpeg`) and add the video again.

Your files are kept in the `patterns` folder of the TPGC data folder, and **Open folder** opens it. Each one gets a tile with a thumbnail. Click the tile to show the file: an image is scaled to fill the display, and a video plays as its looping frames. This computer shows them full screen, or the PGenerator does when it is the pattern generator. A file is sent to the PGenerator when you add it, or the first time you show it there.

To remove a file, press **Delete** under its tile, then **Delete for good**. The file is also deleted from the PGenerator if it is connected.

## Patches for measuring

The patches used for measuring (windows, greyscale steps, colours) are not on this tab. A measurement shows them through the pattern generator. See [Measuring with a meter](Measuring-with-a-Meter).

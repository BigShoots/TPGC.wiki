# TPGC

TPGC (Test Pattern Generator and Calibration) is a desktop app for Windows that shows test patterns, measures a display with a colour meter, and calibrates it. It can calibrate an LG TV automatically, build 3D LUTs for video processors and madVR, and create ICC profiles for computer monitors. The same computer can show the patches, or TPGC can drive a PGenerator, madTPG, a second computer or the pattern generator inside an LG TV.

![The Calibration tab after a greyscale series](images/calibration-greyscale.png)

## Start here

1. [Installation](Installation): download the installer and set up the meter driver.
2. [Interface tour](Interface-Tour): the menus, the tabs and the windows that open from them.
3. [Workflows](Workflows): step-by-step guides for the common jobs.

You can try the app before you own a meter. On the **Calibration** tab, choose **Simulated meter (no hardware)** under **Instrument** and measure a series.

## Common tasks

| I want to... | Read |
| --- | --- |
| Check how accurate my display is | [Measuring with a meter](Measuring-with-a-Meter) |
| Calibrate an LG TV automatically | [LG Auto Cal](LG-Auto-Cal) |
| Calibrate several LG picture modes unattended | [Automation](Automation) |
| Calibrate an LG TV with no HDMI source | [Picture mode clips](Picture-Mode-Clips) |
| Calibrate greyscale or colour by hand | [Workflows](Workflows#calibrate-greyscale-by-hand), [Calibrating colour](Calibrating-Colour) |
| Build a 3D LUT for a video processor or madVR | [3D LUT](3D-LUT), [madVR and madTPG](madVR-and-madTPG) |
| Create an ICC profile for a monitor | [Display profiling](Display-Profiling) |
| Show the patches on another computer | [Companion and ICC Profile Loader](Companion-and-ICC-Profile-Loader) |
| Use a Raspberry Pi running PGenerator as the source | [Pattern generators](Pattern-Generators#pgenerator), [Output signal](Output-Signal) |
| Make my colorimeter more accurate on my display | [Meter profiles](Meter-Profiles) |
| Set Brightness, Contrast and overscan before calibrating | [Diagnostic patterns](Diagnostic-Patterns) |
| Save results or produce a report | [Sessions and reports](Sessions-and-Reports) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## What you need

- A PC with 64-bit Windows. A Linux package is published with each release, and macOS builds are published separately as test versions.
- A supported USB colorimeter or spectrophotometer for measuring. See [Measuring with a meter](Measuring-with-a-Meter#supported-meters).
- A way to put patches on the display: an HDMI or DisplayPort connection from this computer, or one of the other [pattern generators](Pattern-Generators).
- For LG Auto Cal: an LG TV on the same network as the computer. See [LG TV control](LG-TV-Control).

## About

TPGC is free to use, including Auto Cal. It measures with [ArgyllCMS](https://www.argyllcms.com/), which the installer includes. Get new versions from the [releases page](https://github.com/BigShoots/TPGC/releases) and report problems on the [issue tracker](https://github.com/BigShoots/TPGC/issues).

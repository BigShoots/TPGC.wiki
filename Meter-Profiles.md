# Meter profiles

A colorimeter reads each display technology slightly differently, and a meter profile corrects for this. This page covers the two kinds of profile and the **Meter Profiling** tab, where you view, import, export and create them.

## CCSS and CCMX

| | CCSS | CCMX |
| --- | --- | --- |
| What it holds | The spectrum of the display's red, green, blue and white | A 3×3 matrix that corrects one colorimeter to agree with a reference meter |
| Works with | Any compatible colorimeter on the same display technology | The colorimeter it was made for, on that display |
| Made with | A reference spectrophotometer | A reference meter and the colorimeter, measured together, or a matrix you supply |

You choose the profile on the **Calibration** tab, under **Meter profile** in the **Meter** card. Pick the one for your display model if there is one, otherwise leave it on **Auto**, which uses the built-in correction for the selected **Display type**. **No correction** uses the meter's native response.

A spectrophotometer measures the spectrum itself and needs no profile, so the list is disabled for one. A SpyderX can use matching CCMX profiles but not CCSS profiles. A CCMX can only be selected with the colorimeter it was made for. See [Calibration settings](Calibration-Settings#meter).

## The Meter Profiling tab

Open it with the **Meter Profiling** tab, **View > Meter Profiling** (Ctrl+4), or **Open Editor** in the Calibration tab's **Meter** card.

![Meter Profiling tab with a CCSS selected](images/meter-profiling.png)

The left pane has the **Import** and **Create profile** cards and the shared **Patches and timing** card. The right side lists the profiles, with an inspector for the selected one underneath.

### The profile list

Each row shows the **Format** (CCSS or CCMX), **Name**, **Technology**, **Reference or meter** and **Source**. **Installed** profiles come with TPGC; **Custom** profiles are the ones you imported or created. A check mark at the start of a row marks the profile in use for measurements.

- The filter list narrows the rows to **All profiles**, **Custom profiles**, **Installed profiles**, **CCSS only** or **CCMX only**, and the search box filters by name or technology.
- **Use for measurements** makes the selected profile the one the Calibration tab measures with. If a meter is connected, the change applies the next time it is connected.
- **Rename** (type the new name in the box beside it) and **Delete profile** work on custom profiles. Installed profiles cannot be renamed or deleted. Delete asks for confirmation and removes the file.
- **Reload** reads the folder again, and **Open folder** opens the folder that holds your custom profiles.

### Viewing a profile

Select a row to inspect it. A CCSS shows its spectral curves, with a legend giving the peak wavelength of each colour. The line above the plot gives the number of bands and the wavelength range. **Lock X axis (380-780 nm)** keeps every CCSS on the same scale so profiles are easy to compare. A CCMX shows its matrix with the meter and reference it was made with, and the technology and creation date when the file carries them. The corrected XYZ is the matrix times the measured XYZ.

### Exporting

Choose a format beside the **Export** button, then click it: **Export CCSS**, **Export CSV** (the spectral data as a table) or **Export EDR**. A CCMX is always saved as a `.ccmx` file. A CCSS cannot be exported as a CCMX, because a matrix needs readings from a specific colorimeter.

## Importing a profile

1. In the **Import** card, click **Browse…** and choose a `.ccss`, `.ccmx`, `.edr`, `.ti3` or `.csv` file.
2. Enter a **Profile name**.
3. For a TI3 file, choose the display **Technology** used for the conversion.
4. Tick **Replace a profile with the same name** if you are updating one you imported before.
5. Click **Import**.

CCSS and CCMX files are added as they are. TI3, EDR and spectral CSV files are converted to CCSS. An imported CCSS is selected for measurements straight away, because it suits any colorimeter. An imported CCMX belongs to one meter, so it is left for you to choose.

## Creating a profile

To measure a new profile you need:

- A pattern generator running (**Devices > Pattern Generator...**), showing patches on the display you are profiling.
- The meter on the Calibration tab disconnected. Profile creation opens the meters itself.
- The meters plugged in. Click **Look for meters** in the **Create profile** card if they are not listed.

Patches are shown with the patch size and delays from **Patches and timing**, so the correction is made under the conditions it will be used in.

### Creating a CCSS

Use this when you have a spectrophotometer and want a correction that any compatible colorimeter can use on this display technology.

1. Set **Profile type** to **CCSS - spectral display correction**.
2. Choose the display **Technology**.
3. Under **Reference**, select the spectrophotometer.
4. Tick **High-resolution spectrum** if you want it and the instrument supports it. It uses approximately 3.3 nm reconstructed sampling and may not improve absolute colorimetric accuracy.
5. Enter a **Profile name**, for example the display model.
6. Click **Start creation**.
7. Follow each request in the card and click **Continue**: calibrate the spectrophotometer when it asks, then aim it at the patch area of the screen.

TPGC measures red, green, blue and white, builds the CCSS and ends on a black screen. The new profile is selected for the Calibration tab.

### Creating a CCMX

Use this to make one colorimeter agree with a reference meter on one display. Set **Profile type** to **CCMX - meter correction matrix**, then choose a **Method**:

| Method | What it does |
| --- | --- |
| **Measure with a reference meter** | Measures the same red, green, blue and white patches with a reference meter and then with the colorimeter being corrected, and calculates the matrix from the two sets of readings. Select the **Reference** (a spectrophotometer or another colorimeter) and the **Target meter**, and keep both connected. The target colorimeter is read in its uncorrected base mode, so the new matrix is not stacked on another profile. |
| **Import an XYZ correction matrix JSON** | Click **Browse…** beside **Matrix JSON** and choose a `.json` or `.txt` file holding `{"matrix": [[...],[...],[...]]}` or a bare 3×3 array. Review the matrix that appears, then create the CCMX. |
| **Enter a 3x3 correction matrix** | Type the nine values into the **3x3 XYZ correction matrix** grid. **Identity** resets it. |

In each case choose the **Technology** and the **Target meter**, enter a **Profile name** and click the start button (**Start creation** for a measured profile, **Create CCMX** for a supplied matrix). For a measured profile, aim each meter at the patch area when asked and click **Continue**. The technology is stored in the profile for identification; it does not change a supplied matrix.

**Stop** ends a creation in progress. If the start button is unavailable, hover over it: the tooltip says what is missing, such as a profile name, a reference meter, or a running pattern generator.

## Backups

Custom profiles are stored in the TPGC data folder and are included in **File > Export Settings and Data...**. See [Sessions and reports](Sessions-and-Reports#backing-up-settings-and-data).

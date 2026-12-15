# Companion and ICC Profile Loader

TPGC Companion lets a second computer show the measurement patches on its own display while TPGC and the meter stay on the first. The TPGC ICC Profile Loader installs and applies the ICC profiles you create. Both are installed with TPGC.

## When to use the Companion

Use the Companion when the display you want to measure belongs to a different computer from the one running TPGC. A typical case is a home theatre PC or a desktop monitor that you measure from a laptop with the meter attached.

The patches go through the other computer's graphics card and operating system, so you measure the display as that computer drives it. The Companion shows SDR and HDR10 patches.

If the display is connected to the computer running TPGC, you do not need the Companion: use the **TPGC Pattern Generator**. See [Pattern generators](Pattern-Generators).

## Setting up the other computer

1. Install TPGC on the computer whose display you want to measure. In the installer, leave the **TPGC Companion** component ticked. See [Installation](Installation).
2. Open **TPGC Companion** from the Start menu. It starts listening as soon as its window opens, and shows **Waiting for TPGC**.
3. In **Display**, choose the display to measure. To change it, press **Stop**, pick the display, then press **Start**. **Refresh** reads the list of displays again.
4. Note the address under **Address for TPGC**. If the computer has more than one network address, each is listed on its own line.
5. For HDR10 measurements, turn HDR on for that display in the operating system.

When Windows asks whether to allow TPGC through the firewall, allow it. Otherwise the other computer cannot connect.

| Setting | What it does |
| --- | --- |
| **Address for TPGC** | What to type into TPGC on the other computer. |
| **Display** | The display the patch window opens on. |
| **Port** | The network port the Companion listens on, 8090 unless you change it. If you change it, the address shown gains the port, for example `192.168.1.50:8091`. Type it into TPGC exactly as shown. |
| **Start**, **Stop** | Start or stop listening. The display and port can be changed only while stopped. |

On Linux, **TPGC Companion** is in the application menu. On any system you can also start it with `--companion` on the TPGC command line.

## Connecting from TPGC

On the computer with the meter:

1. Open **Devices > Pattern Generator...** and choose **TPGC Companion** in the **Generator** list.
2. Type the address the Companion shows into **Address**.
3. Tick **Cover the whole display** for a borderless full-screen patch window, or clear it for a movable window that each patch fills.
4. Press **Start**.

![The TPGC Companion card in the Pattern Generator window](images/generator-companion.png)

### Pairing

The first time a copy of TPGC connects, the two computers pair:

1. The Companion window shows a six-digit **Pairing code** and the name of the computer asking to pair.
2. In TPGC, a box appears on the TPGC Companion card asking for the code. Type it and press **Pair**.
3. TPGC shows a notification that it has paired, and the patch window opens on the Companion's display.

A code is valid for three minutes. If it expires, or is entered wrongly too many times, press **Start** in TPGC again to get a new one.

Both sides remember the pairing, so later connections need no code. The Companion window lists the computers it is paired with, and the TPGC Companion card lists the Companions TPGC has paired with. **Forget paired computers** on either side clears that list, and the next connection asks for a code again. If you press it in the Companion while a computer is connected, press **Stop** and then **Start** so that computer has to pair again.

### While connected

The Companion window shows **Connected to TPGC on** followed by the other computer's name. The patch window opens on the chosen display while TPGC shows patches. In TPGC, the status line shows the Companion's computer and display, whether HDR is on with the display's peak, and the output bit depth.

- The Companion serves one copy of TPGC at a time.
- The Companion must stay connected for the whole run. If the connection drops, TPGC stops the generator and shows why.
- **Pattern delay (s)** and the other settings on the **Patches and timing** card apply as they do for the TPGC Pattern Generator.
- Whether the display's ICC profile is applied to the patches is set by **Profile handling** in the **Pattern generator** card on the Calibration tab. See [Calibration settings](Calibration-Settings).

Diagnostic patterns from the Patterns tab are not sent to the Companion. They are shown on a display of the computer running TPGC. See [Diagnostic patterns](Diagnostic-Patterns).

## Companion problems

| Message or problem | Try |
| --- | --- |
| **TPGC could not reach the TPGC Companion at ...** | Check that TPGC Companion is open on the other computer, that the address and port match what it shows, and that its firewall lets TPGC in. |
| **Port ... is already in use on this computer. Choose another port.** | Enter a different **Port** in the Companion and press **Start**. Type the new address, with its port, into TPGC. |
| **This computer has no network address.** | Connect the Companion's computer to the network that TPGC's computer is on. |
| **That code is not the one the TPGC Companion shows. Try again.** | Type the six digits shown in the Companion window. |
| **The pairing code expired.** or **The code was wrong too many times.** | Press **Start** in TPGC again to get a new code. |
| **This TPGC Companion is in use by ...** | Another copy of TPGC is connected. Stop the generator there first. |
| **This is not a TPGC that this companion understands.** | Update TPGC on both computers to the same version. |
| **The patch window on the TPGC Companion's computer did not start in time.** | Look at that computer's screen: the window may be asking which display to use. |
| **The patch window program is missing from this installation.** | Reinstall TPGC on the Companion's computer. |

## TPGC ICC Profile Loader

The ICC Profile Loader puts an ICC profile into the operating system's colour management and makes it the profile for a display. On Windows it is installed with TPGC and has its own entry, **TPGC ICC Profile Loader**, in the **TPGC** folder of the Start menu.

TPGC uses it when you apply a profile from the **Display Profiling** tab:

1. Create a profile, or select one you created earlier. See [Display profiling](Display-Profiling).
2. Press **Install & Apply** on the profile.
3. In the **Apply ICC profile** box, choose the display that the profile was made for, then press **Install & Apply**.
4. TPGC hands the profile to the loader and waits for it to confirm. The status line then reads that the profile was applied to that display, and a notification confirms it.

If something goes wrong, the message under the status line says what:

| Message | Meaning |
| --- | --- |
| **The selected display is no longer connected.** | The display was unplugged or turned off after you opened the box. Reconnect it and try again. |
| **The ICC Profile Loader is busy.** | Wait for the loader's current operation to finish, then try again. |
| **The ICC Profile Loader could not apply the profile.** | Open the loader from the Start menu for details. |
| **The ICC Profile Loader did not confirm the profile was applied.** | Check the loader for its current status. |
| **The TPGC ICC Profile Loader is missing from this installation.** | Reinstall TPGC. |

On macOS and Linux, **Install & Apply** works through the TPGC Pattern Generator: start it on the display that should receive the profile, then press **Install & Apply**.

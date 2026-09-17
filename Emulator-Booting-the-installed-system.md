# Booting the installed system

> **This page owns:** starting what text-mode Setup installed — the second half of the install
> (GUI-mode Setup), and the logon screen at the end of it.

Two lines at the firmware prompt, and no checkpoint. The `mkbootscript.py` / `run-boot.py` pair
this page used to describe belonged to the patched-CD era and is no longer the route.

---

## 1. Starting it

Attach the installed disk at **id 0 on the second fast/wide controller**, keep the boot floppy
in the drive, and cold-boot. At `0 >`:

```forth
load fd:,\setup.of          \ once per machine only; skip if you have already done it
load-base loadsize eval

load fd:,\bootdisk.of       \ note: bootdisk, not boot
load-base loadsize eval
```

`bootdisk.of` differs from `boot.of` in two ways: it loads `\PPC\VENEERD.EXE` rather than
`\PPC\VENEER.EXE` — the veneer patched for a disk boot rather than a CD boot — and it hands Open
Firmware `/bandit/53c825@12/sd@0,0` as the boot path instead of the CD.

> **That disk path is hardcoded**, and it is a position no real backplane has: the ANS's seven
> bays are ids 0–6, with 0–3 on the first controller and 4–6 on the second, and id 0 on the
> *first* is the CD. Id 0 on the second is a free SCSI address rather than a bay. The
> configuration dialog offers it because the scripts need it; making `bootdisk.of` discover the
> disk instead is open work.

You should see the HAL come up, the kernel load, and drive letters assigned:

```
HAL: halshinr 0.1 for the Apple Network Server (phase 0)
HAL: C: -> \Device\Harddisk0\Partition1
HAL: D: -> \Device\Harddisk0\Partition2
HAL: IoAssignDriveLetters: boot device '\Device\Harddisk0\Partition2' -> D:
HAL: system path -> 'D:\WINNT'
```

Roughly twelve minutes of emulated time pass before anything appears on screen.

---

## 2. GUI-mode Setup

![The Setup Wizard](images/gui-01-wizard.png)

The wizard is drawn by the **BitBLT engine** — see
[The NT video stack](Theory-The-NT-video-stack). Every page takes Return on its default button
except the three below.

| # | Page | What to do |
|---|---|---|
| 1 | Windows NT Setup (welcome) | Enter |
| 2 | Setup Options | Enter (*Typical*) |
| 3 | Name and Organization | type a name, Tab, type an organisation, Enter |
| 4 | **Registration** | the Product ID — see below |
| 5 | Computer Name | type a name, Enter |
| 6 | Administrator Account | Enter (a blank password is accepted) |
| 7 | **Emergency Repair Disk** | **↓** to *"No, do not create"*, then Enter |
| 8 | Select Components | Enter |
| 9 | Installing Windows NT Networking | Enter |
| 10 | **How to participate on a network** | **↑** to *"Do not connect…"*, then Enter |
| 11 | Finishing Setup | Enter (*Finish*) |
| 12 | Date/Time, Display Properties | Enter through them |
| 13 | Copying files, Saving Configuration | wait |
| 14 | Installed successfully | Enter (*Restart Computer*) |

### If it stops at the backdrop with one grey button

Red HAL console text still on the screen, the blue "Windows NT Setup" backdrop or none of it,
and a single grey `< Back` — and the emulator itself still answers in the Terminal panel. That
is **wall E28**, and it is a HAL version, not a broken disk.

Open Firmware's own Cirrus driver runs before NT whenever its console is on the screen, and it
leaves `SR17 = $66`: bit 6 set, which with linear addressing on puts the BLT register block at
the top of linear space. `cirrus.sys` inherits the bit and writes its registers at `$B8000`
anyway, so nothing ever blits. HALs from commit `daea7d6` onward clear bit 6 before the driver
loads. To check which you have, type `debug.log 54m30 level=1` in the Terminal panel *before*
`bootdisk.of` and watch for the HAL's line:

```
[54m30] 1 SR17 = $26: memory-mapped BLT registers at $B8000        ← fixed HAL
[54m30] 1 SR17 = $66: memory-mapped BLT registers at the top ...   ← old HAL, only
```

Two ways to get the fixed HAL onto a disk. Rebuild the floppy (`make floppy ISO=…`) and run
text-mode Setup again; or overwrite `hal.dll` in place on the ARC system partition — the copy
the loader uses is the one on partition 1, not `\WINNT\system32` — which works when the new
file is the same size (48,128 bytes for the builds so far).

Headless runs never showed this, because they read Open Firmware over the serial port and OF
never touched the card. See [When your instrumentation lies](Debugging-When-your-instrumentation-lies) §8.

### The three that are not Enter

**Registration.**

![The Registration page](images/gui-02-registration.png)

The Product ID from your Certificate of Authenticity, in three boxes around the literal `OEM`.
**The boxes do not auto-advance** — you must **Tab** between them. Typing all seventeen digits
straight through leaves five in the first box and the other two empty, and Setup answers *"The
Product Id you entered is not valid"*, which reads exactly like a rejected key and is not one.

**Emergency Repair Disk** defaults to *"Yes, create"*, and there is no floppy NT can write here —
the drive it sees is the RAM disk `adbport.sys` serves. Press **↓** for *"No"*.

**Network participation** defaults to *"This computer will participate on a network"*, which
leads to an adapter search this machine has nothing to answer. The search finds nothing, `Next`
stays greyed out, and Return lands on `Back` instead — so pressing Enter walks between those two
pages for ever. Press **↑** for *"Do not connect this computer to a network at this time"*, which
skips the whole networking branch.

### The end

![Windows NT 4.00 has been installed successfully](images/gui-03-installed.png)

Save the disk before you stop the machine —
[Capturing the installed image](Emulator-Capturing-the-installed-image).

---

## 3. The logon screen

Cold-boot the finished disk the same way, and:

![The Windows NT logon screen](images/logon.png)

*Microsoft Windows NT Workstation 4.0 with Microsoft Internet Explorer*, on the teal desktop,
drawn entirely by the BitBLT engine. Two screenshots six seconds of emulated time apart are
byte-identical, so it is settled and waiting rather than still drawing.

---

## 4. Restarting

NT's own restart works as of 17 September: the HAL sends Cuda pseudo-command `$11`, RESET
SYSTEM, and the machine resets. Before that `HalReturnToFirmware` was a stub that disabled
interrupts and spun, so *"Restarting computer…"* never went anywhere.

If you are using an older HAL, or an installed disk whose `\OS\WINNT40\HAL.DLL` predates the
fix, that restart still hangs — and note the disk carries **its own copy** of the HAL, so a new
floppy alone does not fix it:

```bash
python3 tools/fatput.py <disk.img> 1 '\OS\WINNT40\HAL.DLL' build/hal.dll
```

Partition **1** is the 32 MB ARC system partition, not the 478 MB one.

---

## Next

- [Capturing the installed image](Emulator-Capturing-the-installed-image)
- [Iterating on the HAL](Emulator-Iterating-on-the-HAL)
- [The NT video stack](Theory-The-NT-video-stack)

# Running text-mode Setup

> **This page owns:** the end-to-end recipe for installing Windows NT 4.0 onto an emulated
> Apple Network Server — from the computer-type menu to *"This portion of Setup has completed
> successfully"*.

This is the longest single operation in the project: roughly **35–60 minutes** of emulated time,
sixty-one screens, and a disk image at the end of it. Read the whole page before starting one —
several of the steps are ordering-sensitive, and finding out at minute forty is expensive.

---

## Before you start

You need all of these. Each links to the page that produces it.

| | |
|---|---|
| A built emulator | [Getting Granny Smith](Emulator-Getting-Granny-Smith) — and note it needs a **specific branch**, not mainline |
| An ANS ROM and an NT 4.0 PowerPC CD image | [Media you must supply](Emulator-Media-you-must-supply) |
| `build/hal.dll` | [Building the HAL](Emulator-Building-the-HAL) |
| A patched CD image, or the patch files for one | [Making an OEM CD](Emulator-Making-an-OEM-CD) |
| A partitioned disk image | [Preparing disks](Emulator-Preparing-disks) |
| A **pre-`go` checkpoint** | see below |
| Free disk space | each run materialises roughly **1.1 GB** of copy-on-write deltas |

### The pre-`go` checkpoint

Almost nothing here starts from a cold boot. A checkpoint taken at the Open Firmware prompt —
with the veneer loaded and `go` **not yet typed** — is the starting point for every run, and it
is also the only point at which some patches can be applied.

That last part is a trap worth stating plainly. Anything the veneer or `SETUPLDR` reads *once*, at
startup, must be patched **before `go`**. A checkpoint taken later, at Setup's menus, already has
those files parsed and cached, and a patch applied there appears to do nothing at all. The
`TXTSETUP.SIF` edits from [Making an OEM CD](Emulator-Making-an-OEM-CD) are in that category.

---

## Understanding the two disks

This is the part that most often confuses people on a first run, so it is worth a diagram.

```
   tmp/nt-hal.iso          ← your CD image           }
   tmp/nt-hdd-...img       ← your prepared hard disk }  never read once a checkpoint exists

              checkpoint.load
                    │
                    ▼
   /tmp/gs-image-ro/xxxx.delta      ← the CD,   copy-on-write
   tmp/ckpt-daemon/yyyy.delta       ← the disk, copy-on-write
                    │
                    ▼
              the guest sees these
```

A checkpoint carries the state of every attached image. Loading one creates a **fresh delta** per
writable image and seeds it from the checkpoint. From that moment the base files on disk are
**never read again** — so editing `nt-hal.iso` after loading a checkpoint has no effect
whatsoever, and every patch has to go into the delta instead.

That is what `--delta-patch` (for the CD) and `--disk-delta` (for the hard disk) are for.
→ [Checkpoints and deltas](Emulator-Checkpoints-and-deltas)

---

## The run

From the Granny Smith checkout, with the daemon running. `$HAL` is wherever you cloned
`powermac-nt-hal`:

```bash
HAL=/path/to/powermac-nt-hal

# Ten Page Downs to get through the licence agreement
ARGS=""; for i in $(seq 1 10);  do ARGS="$ARGS --adb-then #121"; done
# Beats: a keystroke that does nothing, to let the file copy make progress
POST=""; for i in $(seq 1 50);  do POST="$POST --adb-then #61";  done
# Enter at the completion screen, then more beats so NT flushes before capture
TAIL="--adb-then \n"; for i in $(seq 1 15); do TAIL="$TAIL --adb-then #61"; done

python3 $HAL/tools/run-hal.py \
    --ckpt   tmp/nt-kbd-menu-oem.ckpt \
    --iso    tmp/nt-hal.iso \
    --out    tmp/hal/setup.log --quiet 24 \
    --computer-ups 3 \
    --delta-patch $HAL/build/hal.dll \
    --delta-patch tmp/hal/oem-ppc-dir.bin@209 \
    --disk-delta  tmp/ckpt-daemon=tmp/nt-hdd-512mb-two.img \
    --poke 0x5474c=0x60000000 \
    --bp <videoprt-address> --onbreak "machine.memory.poke.l <addr> 0x38600000" \
    --screenshot tmp/hal/setup.png \
    --adb-then "\n" --adb-then "\n" $ARGS \
    --adb-then "#100" --adb-then "\n" --adb-then "#61" --adb-then "#61" \
    --adb-then "\n" --adb-then "\n" --adb-then "\n" --adb-then "#53" $POST $TAIL
```

### What each argument is doing

| Argument | Why |
|---|---|
| `--ckpt` | the pre-`go` checkpoint |
| `--computer-ups 3` | how many Up presses reach our entry in Setup's hardware menu. `5` is *MOTOROLA PowerStack* on a stock CD; `3` is the slot `mkoem.py` repurposes |
| `--delta-patch $HAL/build/hal.dll` | writes the HAL into the CD's delta at the extent Setup will copy from |
| `--delta-patch …oem-ppc-dir.bin@209` | the CD directory record, carrying **the HAL's length**. Re-generate it whenever the HAL changes size, or Setup's post-copy checksum will fail |
| `--disk-delta` | splices the prepared disk into the disk delta after the load |
| `--poke 0x5474c=…` | the veneer's CD-only raw-open workaround ([the ledger](Project-Ledger-of-workarounds), row 4) |
| `--bp` / `--onbreak` | the video bypass — see the warning below |
| `--adb-then` | one keystroke, then a screenshot. `#nnn` is a raw ADB key code; `\n` is Return |
| `--screenshot` | writes `setup-00.png`, `setup-01.png`, … one per keystroke |

### The one argument you must recompute

`--bp` / `--onbreak` is the `VideoPortVerifyAccessRanges` bypass
([the ledger](Project-Ledger-of-workarounds), row 6). Without it, Setup stops almost immediately
with:

> Setup has encountered a fatal error while initializing your computer's video.
> (0, 0xC0000034)

`0xC0000034` is `STATUS_OBJECT_NAME_NOT_FOUND` — no `\Device\Video0` was created.

**Its addresses depend on where `videoprt.sys` happens to load, which moves whenever the HAL
changes size.** Copying them from an older command is the most likely reason a previously working
recipe stops working. Recompute them from the HAL's own module list, which it prints during
phase 1 of any run:

```
HAL: module VIDEOPRT.SYS at 80705000 size 00007720
```

The base address there plus the function's RVA gives the breakpoint; the poke address is the
physical equivalent with the little-endian word munge applied (`^ 4`).
→ [Little-endian PowerPC](Theory-Little-endian-PowerPC),
[Debugging recipes](Debugging-Recipes)

---

## The screens, in order

Screenshots of every one are in
[`traces/`](https://github.com/pappadf/powermac-nt-hal/tree/main/traces).

| | Screen | What to expect |
|---|---|---|
| 01 | Welcome | |
| 02 | Mass storage detection | Enter to accept |
| 03 | Licence agreement | ten Page Downs, then F8 (`#100`) |
| 09 | Hardware list | should read **"Apple Network Server 500/700"** |
| 10 | No system partition | only if the disk was not prepared |
| 11–14 | Partition list, free space | |
| 15 | Create and format | |
| 16 | Install directory | `\WINNT` |
| 17–18 | Disk examination, install on existing volume | |
| 19–21 | Creating `\WINNT`, copying files | the long stretch; the beats exist for this |
| 22 | **"This portion of Setup has completed successfully"** | |

If screen 09 offers a Motorola or IBM machine rather than the Network Server, the OEM patches did
not take — see the note about the pre-`go` checkpoint above.

---

## Afterwards: capturing the disk

**Always check the image afterwards.** Installs used to come out with files whose directory entry
claimed a size the allocated clusters could not cover, which NT later refuses to load with
`STATUS_FILE_CORRUPT_ERROR` — in a way that looks nothing like a storage bug. Up to **98 files**
were affected, including drivers and two registry hives.

That was a HAL defect (`IoMapTransfer` promising the SCSI chip a contiguous run across pages that
were not) and it is fixed — see
[Capturing the installed image](Emulator-Capturing-the-installed-image) §2 — but the check costs
seconds and is the only thing that tells you an install is sound before you build on it.

Letting the run press Enter at the completion screen and continue for a while — the `$TAIL` above
does exactly that — is still good hygiene, since it lets NT shut down cleanly. Then capture and
**check**:

```bash
python3 $HAL/tools/savedisk.py tmp/ckpt-daemon tmp/nt-installed.img --check
```

```
tmp/nt-installed.img: 1048576 sectors (536870912 bytes) from 75cd23a9….delta
check: every file's cluster chain covers its size
```

If it reports truncated files, the capture is not usable. Do not try to repair them one by one;
re-run and capture later. → [Capturing the installed image](Emulator-Capturing-the-installed-image)

---

## When it stops somewhere new

A first move that almost always pays: look at the **screenshots**. `--screenshot` writes one per
keystroke, and the screen where things went wrong is usually obvious.

| Symptom | Likely cause |
|---|---|
| Hardware list shows a Motorola/IBM machine | OEM patches not applied at the pre-`go` checkpoint |
| *"The file halshinr.dll was not copied correctly"* | the CD directory record's length does not match the HAL — re-run `mkoem.py` |
| *"fatal error while initializing your computer's video"* | the video bypass is missing or its addresses are stale |
| Setup never finds a disk | the SCSI model patch, or `--disk-delta` picked the wrong delta |
| No system partition offered | the disk was not prepared — see [Preparing disks](Emulator-Preparing-disks) |
| Everything stalls with no output | check the daemon is alive; check free disk space |

For anything that ends in a bugcheck rather than a Setup message, go to
[Decoding a bugcheck](Debugging-Decoding-a-bugcheck).

---

## Honesty about this recipe

Three of the arguments above are **workarounds, not settings**, and they are the reason this is
not yet a one-command install:

- `--poke 0x5474c` patches a Microsoft binary in memory,
- `--bp`/`--onbreak` defeats a resource-conflict check that is arguably correct,
- `--disk-delta` exists because the machine has no way to partition its own disk.

All three, and everything else of the kind, are enumerated with what would replace them on
[the ledger of workarounds](Project-Ledger-of-workarounds). None of them is hidden, and none of
them is permanent.

---

## Next

- [Capturing the installed image](Emulator-Capturing-the-installed-image) — getting a usable
  image out.
- [Booting the installed system](Emulator-Booting-the-installed-system) — starting what you just
  installed.
- [Iterating on the HAL](Emulator-Iterating-on-the-HAL) — changing the HAL without doing any of
  this again.

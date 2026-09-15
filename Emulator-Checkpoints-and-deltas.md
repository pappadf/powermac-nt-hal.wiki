# Checkpoints and deltas

> **Rebuilding the emulator invalidates every checkpoint.** A checkpoint stores the build ID
> (`__DATE__ " " __TIME__`) of the binary that wrote it and `checkpoint.c` refuses a mismatch —
> so a one-line fix to the emulator silently breaks every saved state in the tree, and
> `run-boot.py` dies with *"Failed to open checkpoint file for reading"*.
> [`tools/restamp-ckpt.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/restamp-ckpt.py)
> rewrites the header **when the rebuild changed no checkpointed structure** — verify that
> yourself; a change to a device's registers or a serialised struct means regenerating instead.
>
> Since `mkcoldboot.py` exists, the pre-`go` checkpoint saves only ~2 minutes (a full cold boot is
> about three). Checkpoints taken *mid-Setup* are where the value is: one at the GUI wizard turned
> a 20-minute replay into 20 seconds. Treat them as an accelerator, never as evidence — one
> restored a page behind the state it was saved at.

> **This page owns:** the copy-on-write model every run on this project depends on — and the two
> ways it will quietly mislead you.

A cold boot from ROM to Setup's hardware menu takes about ten minutes. Nobody debugs a HAL ten
minutes at a time, so essentially every experiment here starts from a **checkpoint**: a saved
emulator state, restored in seconds.

That convenience comes with a model you have to hold in your head, because once a checkpoint
exists, **your disk image files stop being read at all** — and nothing tells you.

---

## 1. What a checkpoint contains

Everything: CPU registers, memory, device state, and the contents of every attached image. It is
a complete machine, frozen.

```bash
checkpoint.save "tmp/nt-kbd-menu-oem.ckpt"
checkpoint.load "tmp/nt-kbd-menu-oem.ckpt"
```

Sizes are what you would expect from "everything": the NT checkpoints on this project are
**780 MB and up**.

---

## 2. What `checkpoint.load` does to your images

This is the part that matters.

```
   tmp/nt-hal.iso            ← your CD image             }  after a checkpoint.load,
   tmp/nt-hdd-512mb.img      ← your prepared hard disk   }  neither is ever read again

                 checkpoint.load
                       │
                       ▼
   /tmp/gs-image-ro/xxxxxxxx.delta      ← the CD,   ~600 MB
   tmp/ckpt-daemon/yyyyyyyy.delta       ← the disk, ~540 MB

                       ▼
                the guest reads and writes these
```

For each writable image, the load creates a **fresh copy-on-write delta** and seeds it from the
state inside the checkpoint. From that moment the guest reads the delta. Your base files on disk
are untouched — and irrelevant.

**The consequence that catches everyone once:** editing `nt-hal.iso` after loading a checkpoint
has no effect whatsoever. No error, no warning; the machine simply behaves as though you had not.
The same is true of writing a fresh `hal.dll` over the CD's copy.

### So patches go into the delta

That is what these options exist for:

| | |
|---|---|
| `run-hal.py --delta-patch <file>[@lba]` | write a file into the **CD's** delta at a block |
| `run-hal.py --disk-delta <dir>=<raw.img>` | splice a prepared **disk** image into the disk delta |
| `run-boot.py <script> <image>` | the same splice, for booting an installed system |

A directory argument means "the newest delta in here whose block count matches the image", which
is almost always the right one.

### And captures come out of the delta

The delta's data area is a plain linear image of the disk, so capturing an installed system means
copying that area out:

```bash
python3 tools/savedisk.py tmp/ckpt-daemon tmp/nt-installed.img --check
```

→ [Capturing the installed image](Emulator-Capturing-the-installed-image)

The delta format is simple enough to state: a 24-byte header, a two-bits-per-sector allocation
map, then the sectors.

---

## 3. It will fill your disk

Every restore materialises a new delta and **does not clean up the old ones**. A day's work
routinely produces a dozen, at roughly 1.1 GB per run with both a CD and a disk attached.

```bash
du -sh tmp/ckpt-daemon /tmp/gs-image-ro
```

Deltas that the daemon does not currently hold open are throwaway. The one it *is* using can be
identified through its open file descriptors:

```bash
ls -l /proc/$(pgrep -f 'gs-headless.*daemon')/fd | grep -o '[0-9a-f]*\.delta'
```

Everything else in those directories can be deleted. Doing this before a long run is a good
habit; discovering it after a run dies from a full volume is the alternative.

---

## 4. Two ways checkpoints mislead you

### A checkpoint is taken *after* whatever it has already read

Anything the firmware or the loader reads **once**, at startup, is already parsed and cached by
the time a later checkpoint is taken. Patch it at that checkpoint and it does nothing at all — no
error, no warning, just the old behaviour.

`TXTSETUP.SIF` is the canonical example: patched at Setup's hardware menu it is inert, because
`SETUPLDR` read it minutes earlier. It has to be patched at a **pre-`go` checkpoint**, before the
veneer starts.

The general rule: **anything read once at startup must be patched before `go`.**
→ [Making an OEM CD](Emulator-Making-an-OEM-CD)

### A rebuilt checkpoint does not carry your pokes

A checkpoint freezes the machine *including* every patch you had applied by hand. Rebuild that
checkpoint from a fresh cold boot and any patch you forget to re-apply is silently gone.

This bit hard once: a new boot checkpoint was built without the eleven bytes that rename the
veneer's SCSI model string, the controllers stopped being recognised, and
`INACCESSIBLE_BOOT_DEVICE` came back — looking *exactly* like a regression in the HAL. It was
wall 28, it was self-inflicted, and the lesson is that **the recipe that builds a checkpoint is
as much a part of the system as the code.**

This is why the patch set is now generated by
[`tools/mkbootscript.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/mkbootscript.py)
rather than typed.

---

## 5. Checkpoints and emulator rebuilds

A checkpoint records the build ID of the emulator that wrote it, and the emulator refuses to load
a mismatch. That is correct in general — a rebuild can change a checkpointed structure — but it
means a trivial emulator change invalidates checkpoints that cost ten minutes each.

When you know the rebuild changed nothing that is checkpointed,
[`tools/restamp-ckpt.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/restamp-ckpt.py)
rewrites the stamp:

```bash
python3 tools/restamp-ckpt.py build/headless/gs-headless tmp/*.ckpt
```

**Verify that yourself before using it.** The tool cannot check the claim, and a checkpoint
restored into an emulator whose device structures have changed will fail in ways that look like
hardware bugs.

---

## 6. The daemon keeps state after a run

Worth knowing because it saves whole runs: when a script finishes, the machine is still loaded.
You can connect and inspect memory, registers and the screen without re-running anything.

More than once on this project the answer to "what was that address?" was available for free,
minutes after the run that produced it, from a daemon nobody had touched.
→ [The emulator shell](Debugging-The-emulator-shell)

---

## Next

- [Capturing the installed image](Emulator-Capturing-the-installed-image)
- [Running text-mode Setup](Emulator-Running-text-mode-Setup)
- [The ledger of workarounds](Project-Ledger-of-workarounds) — rows 13 and 14 are both artefacts
  of this model

# Capturing the installed image

> **This page owns:** getting a usable disk image out of a Setup run, and how to tell whether you
> got one.
>
> **Corrected 14 September 2026.** This page used to blame truncated files on capturing before NT
> flushed, and prescribe "capture later". That was wrong — see §2. The cure is a HAL fix that is
> already in the tree; the checking procedure below was right all along and is still the thing to
> run.

```bash
python3 tools/savedisk.py tmp/ckpt-daemon tmp/nt-installed.img --check
```

```
tmp/nt-installed.img: 1048576 sectors (536870912 bytes) from 75cd23a9….delta
check: every file's cluster chain covers its size
```

Read `--check` before trusting anything. The rest of this page is why.

---

## 1. Why the delta *is* the disk

When a checkpoint is loaded, the emulator creates a fresh copy-on-write **delta** for each
writable image and seeds it from the checkpoint. From then on the guest reads and writes the
delta, and your base image file is never touched.

So capturing an installed system is not a matter of copying your disk image — that file is
unchanged and empty. It is a matter of copying the delta's **data area**, which is a plain linear
image of the disk:

```
delta file:  [ 24-byte header ][ 2-bits-per-sector map ][ ---- the sectors ---- ]
                                                          ^^^^^^^^^^^^^^^^^^^^
                                                          this is your disk
```

`savedisk.py` works that geometry out and writes the sectors to a file. It is the exact inverse
of the splice that `run-boot.py` and `run-hal.py --disk-delta` perform going the other way.
→ [Checkpoints and deltas](Emulator-Checkpoints-and-deltas)

Point it at a directory and it takes the newest usable delta in it, which is almost always what
you want:

```bash
python3 tools/savedisk.py tmp/ckpt-daemon tmp/nt-installed.img --check
```

---

## 2. Truncated files — what they were, and what they were not

**This is the part to actually read**, because the obvious explanation was wrong twice.

The symptom: an image that mounts and boots, with some files whose **directory entry claims a
size their allocated clusters cannot cover**. Everything looks fine until NT loads one of them:

```
STOP: c000026c {Unable to Load Device Driver}
\SystemRoot\System32\Drivers\Msfs.SYS device driver could not be loaded.
Error Status was 0xc0000102
```

`0xC0000102` is `STATUS_FILE_CORRUPT_ERROR`, and it is entirely correct — `MSFS.SYS` had 16 KB
allocated against a recorded size of 42 KB. Captures carried 70 to 98 such files, clustered
alphabetically (`MSFS`, `MUP`, `NDIS`, `NET*`, `NDDE*`).

### It was not the capture

That alphabetical clustering *looks* exactly like a snapshot taken part-way through a copy, which
is why this page once told you to press Enter at the completion screen and capture after NT had
shut down. **That was tried and changed nothing.** Driving the restart all the way to
`Restarting computer…` produced an image with the same damage.

### It was not cache coherency either

The second theory was that a dirty FAT sector sat in the 604's write-back cache while the
bus-master 53C825A DMAed the stale copy out. `HalFlushIoBuffers` really did bail out for
everything except a paging read, so the theory fitted the code. Sweeping the range with `dcbf` in
both directions **also changed nothing**: Bandit is coherent with the 604, as `dma.c`'s own header
had said all along, and the change was reverted.

### What it actually was

The corrupted FAT entries decoded as **PowerPC machine code**. Searching the image found the same
block in three places: both FAT copies, and its legitimate home in a data cluster belonging to
`\WINNT\SYSTEM32\NOTEPAD.EXE`. A file's data was landing on top of NT's cached FAT page, and NT
was writing that page back to disk.

`IoMapTransfer` — the HAL routine that tells the SCSI chip how many bytes from one physical
address are safe to transfer in a single run — extended that run with

```c
pages[idx + (run >> 12)] == pages[idx] + (run >> 12)
```

For a buffer starting at page offset `0x200` the first run is `4096 - 0x200 = 3584`, so
`run >> 12` is **0**: the test compares a page with *itself*, passes, and swallows the next whole
page without checking it is contiguous. The check is permanently one page behind. The HAL then
promises "5120 contiguous bytes" across two pages that are not, and everything past the first page
boundary is read from — or written to — the neighbouring physical page.

The page a run would grow into is at `(run + inpage) >> 12`. With `inpage == 0` the old index came
out right by accident, which is why page-aligned buffers were never harmed and the damage looked
random.

It was found by making the emulator log the host address and byte count of every bus-master
transfer (`--log scripts=2`), not by reading the code. Every corrupting write's buffer began at a
non-zero page offset; that was the tell.
→ [`STORY.md` wall 50](https://github.com/pappadf/powermac-nt-hal/blob/main/STORY.md),
[When your instrumentation lies](Debugging-When-your-instrumentation-lies)

### How to know

```bash
python3 tools/savedisk.py tmp/ckpt-daemon tmp/nt-installed.img --check
```

`--check` walks every file on every partition and compares the cluster chain against the recorded
size:

```
check: 98 truncated files:
   p2\WINNT\SYSTEM32\DRIVERS\NDIS.SYS: 8192 of 232976
   p2\WINNT\SYSTEM32\DRIVERS\MUP.SYS: 16384 of 131952
   p2\WINNT\SYSTEM32\DRIVERS\MSFS.SYS: 16384 of 42512
   ...
```

A clean capture says so in one line.

---

## 3. If a capture is bad

**Check you are on a HAL that contains the `IoMapTransfer` fix**, and re-run Setup. Nothing about
the capture procedure repairs an image damaged during the install.

Repairing individual files is possible — two registry hives were once restored from their own
`.SAV` copies with
[`tools/fatput.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/fatput.py), which
is what NT's own repair option does — but it does not scale past a handful, and a partially
repaired image is a debugging hazard: you no longer know which subsequent failure is real. It is
no longer needed and no longer recommended.

---

## 4. Status

**Clean captures are routine now.** The first one was taken on 14 September 2026, immediately
after the `IoMapTransfer` fix, and verifies three ways: every cluster chain covers its file's
size, all seven registry hives are complete (`SYSTEM` and `DEFAULT` had been truncated in *every*
previous install), and the FAT regions a crude "does this look like data" heuristic flagged turn
out to be plain sequential allocation.

`--check` has been validated in both directions — 98 truncated files on the known-bad image, none
on a freshly prepared blank disk, none on a good capture. Run it every time anyway: it costs
seconds and it is the only thing standing between a subtle image defect and a week of chasing
ghosts in the kernel.

---

## 5. What to do with the image

| | |
|---|---|
| Boot it | [Booting the installed system](Emulator-Booting-the-installed-system) |
| Swap in a rebuilt HAL | [Iterating on the HAL](Emulator-Iterating-on-the-HAL) |
| Look inside it | `tools/fatls.py` lists it, `tools/fatcat.py` extracts one file |

A quick sanity check worth doing on any fresh capture — confirm the HAL on the disk is the one you
built:

```bash
python3 tools/fatcat.py tmp/nt-installed.img 1 '\OS\WINNT40\HAL.DLL' /tmp/hal-from-image.dll
cmp build/hal.dll /tmp/hal-from-image.dll && echo "identical"
```

---

## Next

- [Booting the installed system](Emulator-Booting-the-installed-system)
- [Checkpoints and deltas](Emulator-Checkpoints-and-deltas)

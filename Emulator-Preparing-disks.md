# Preparing disks

> **This page owns:** creating the partitioned disk NT's Setup expects, and why a blank one will
> not do.

```bash
python3 tools/mkarcdisk.py tmp/nt-hdd-512mb-two.img \
        --part 4096:65536:ARCSYSTEM \
        --part 69632:0:WINDOWSNT
```

That produces a disk with an MBR and two empty FAT16 partitions: a 32 MB system partition and the
rest of the disk to install into.

The rest of this page is why those numbers, and why the step exists at all.

---

## 1. Why Setup will not start on a blank disk

NT's text-mode Setup on an ARC machine refuses to begin until it finds a **FAT partition with at
least 750 KB free** on the boot disk. That partition is where `OSLOADER.EXE` and the HAL are
copied, so that the firmware has something to load before any NT filesystem is involved. On a PC
the equivalent is the active primary partition; on ARC it is called the *system partition* and it
must be FAT.

On real ARC hardware, creating it is the firmware vendor's job: `ARCINST.EXE` ships with the
machine, partitions the disk, and writes the system partition before NT is ever run.

**The Network Server has no such tool.** Its firmware is Open Firmware, which knows nothing about
ARC system partitions. So the disk has to arrive already partitioned, and this is the tool that
does it.

Nothing in `mkarcdisk.py` is machine-specific: it writes a plain MBR and plain FAT16 boot sectors.
It is a stand-in for `ARCINST`, not for anything Apple-flavoured.

---

## 2. The layout, and why

```
LBA 0          MBR                      partition table, no boot code
LBA 4096       partition 1, 32 MB       FAT16, label ARCSYSTEM     ← OSLOADER + the HAL
LBA 69632      partition 2, rest        FAT16, label WINDOWSNT     ← \WINNT
```

**Why 32 MB for the system partition.** It only has to hold `OSLOADER.EXE`, `VENEER.EXE` and
`HAL.DLL` — under a megabyte in total. 32 MB is comfortable and keeps the FAT small.

**Why start at LBA 4096 rather than 63.** Nothing requires it; it leaves room and keeps the
numbers legible in traces, which matters more than it sounds when you are reading a firmware log
that prints sector numbers all day.

**Why a second partition at all.** Setup can create one itself — but doing so exercises its own
partition-creation path, which crashed on this machine until recently. Pre-creating both dodges
that. It is [ledger](Project-Ledger-of-workarounds) row 13, it is scaffolding rather than a fact
about the hardware, and it is worth retrying now that the underlying crash has been fixed.

---

## 3. Options

```
mkarcdisk.py <image> [--part START:SECTORS[:LABEL]] ...
```

| | |
|---|---|
| `--part START:SECTORS[:LABEL]` | a primary FAT16 partition. `SECTORS` of `0` means "to the end of the disk". Repeatable, up to four |
| `--start` / `--sectors` / `--label` | shorthand for a single `--part` |
| `--spt`, `--heads` | CHS geometry, if you need it to match something |

The simplest possible invocation gives one partition covering the whole disk:

```bash
python3 tools/mkarcdisk.py disk.img
```

The image file must already exist at the size you want. Create one with whatever you like:

```bash
truncate -s 512M tmp/nt-hdd-512mb-two.img
```

---

## 4. Checking the result

```bash
python3 tools/fatls.py tmp/nt-hdd-512mb-two.img
```

```
=== partition 1: type 0x06, LBA 4096, 65536 sectors (32 MB) ===
   'FAT16' label 'ARCSYSTEM'  1 sec/cluster  256 sec/FAT  root at LBA 4609
   (empty)

=== partition 2: type 0x06, LBA 69632, 978944 sectors (478 MB) ===
   'FAT16' label 'WINDOWSNT'  16 sec/cluster  239 sec/FAT  root at LBA 70111
   (empty)
```

`fatls.py` reads FAT16 from the host with nothing mounted — `mount -o loop` is unavailable in a
container and `mtools` is not worth a dependency. It is the same tool used later to check what an
installed system actually contains.

---

## 5. Getting it into a run

A prepared disk is **not** simply attached and used. Once a checkpoint exists, the emulator reads
a copy-on-write delta rather than your file, so the image has to be *spliced in* after the
checkpoint loads:

```
--disk-delta tmp/ckpt-daemon=tmp/nt-hdd-512mb-two.img
```

This is [ledger](Project-Ledger-of-workarounds) row 14 — a test-rig convenience, not a property
of the machine. → [Checkpoints and deltas](Emulator-Checkpoints-and-deltas)

---

## Next

- [Making an OEM CD](Emulator-Making-an-OEM-CD)
- [Running text-mode Setup](Emulator-Running-text-mode-Setup)

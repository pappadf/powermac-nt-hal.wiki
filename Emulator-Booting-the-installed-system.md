# Booting the installed system

> **This page owns:** starting what Setup installed — and the boot configuration this machine
> cannot keep.

```bash
python3 tools/mkbootscript.py --veneer /path/to/PPC/VENEER.EXE \
                             --ckpt   tmp/nt-pre-go-big2.ckpt \
                             --out    tmp/boot.gs

python3 tools/run-boot.py tmp/boot.gs tmp/nt-installed.img --log tmp/boot.log
```

Two commands, and one of them exists entirely because of a problem this machine has and a PReP
machine does not.

---

## 1. Why this is not just "reboot"

On a real ARC machine, restarting after Setup is uneventful. Setup wrote the boot configuration
into NVRAM; the firmware reads it back, finds `OSLOADER.EXE` where it was told, and starts the
installed system.

**This machine has no ARC NVRAM.** Setup writes the configuration correctly — through the HAL's
`HalSetEnvironmentVariable`, which is a real implementation — and the restart loses every
variable, because the store is plain memory.

```
HAL: env set 'LoadIdentifier'  = 'Windows NT Workstation Version 4.00'
HAL: env set 'OsLoader'        = 'multi(0)scsi(1)disk(0)rdisk(0)partition(1)\os\winnt40\osloader.exe'
HAL: env set 'OsLoadPartition' = 'multi(0)scsi(1)disk(0)rdisk(0)partition(2)'
HAL: env set 'OsLoadFilename'  = '\WINNT'
HAL: env set 'SystemPartition' = 'multi(0)scsi(1)disk(0)rdisk(0)partition(1)'
```

Those eight lines are correct, and they are gone a second later.

So booting an installed system here means **supplying the environment from outside** — writing it
into the veneer's own table at the moment the loader first asks. That is what `mkbootscript.py`
generates.

It is [ledger](Project-Ledger-of-workarounds) rows 11, 12 and 16, and retiring them — an
environment store backed by Open Firmware's nvram — is probably the most valuable piece of
outstanding work on the project.
→ [ARC](Theory-ARC) §6

---

## 2. What the generated script does

In order:

1. **Loads a pre-`go` checkpoint** — the Open Firmware prompt, veneer loaded, `go` not yet typed.
2. **Applies the veneer fixes that a disk boot needs**, and — importantly — *restores* the ones
   that are CD-only. → §4
3. **Points `/chosen`'s `bootpath`** at the hard disk rather than the CD.
4. **Puts the boot file path** somewhere it cannot overrun anything.
5. **Types `go`.**
6. **Waits for the loader's first environment lookup**, and at that breakpoint writes ten
   variables into the veneer's table.
7. Runs, capturing serial output and screenshots.

### The environment it injects

| Variable | Value |
|---|---|
| `SYSTEMPARTITION` | `multi(0)scsi(1)disk(0)rdisk(0)partition(1)` |
| `OSLOADER` | `…partition(1)\os\winnt40\osloader.exe` |
| `OSLOADPARTITION` | `…partition(2)` |
| `OSLOADFILENAME` | `\WINNT` |
| `OSLOADOPTIONS` | `NODEBUG` |
| `LOADIDENTIFIER` | `Windows NT Workstation Version 4.00` |
| `AUTOLOAD` / `COUNTDOWN` | `YES` / `5` |
| `LASTKNOWNGOOD` | `FALSE` |
| `PROCESSORS` | `1` |

**One detail that will cost you an hour if you meet it cold.** Entries must be stored as the name
and value **concatenated with no separator** — not `NAME=value`. The veneer's lookup compares
`strlen(name) - 1` characters and its getter returns `entry + strlen(name)`, so an `=` between
them comes back as the first character of every value, producing boot paths like
`=multi(0)scsi(1)…` and a set of failures that look nothing like a string bug.
→ [The veneer](Theory-The-veneer) §5

---

## 3. Options

```
mkbootscript.py --veneer <VENEER.EXE> --ckpt <pre-go.ckpt> [--out script.gs]
```

| | |
|---|---|
| `--veneer` | **your** `VENEER.EXE`. Two byte ranges are read out of it, so no Microsoft code is stored in this project |
| `--ckpt` | a pre-`go` checkpoint |
| `--system-partition`, `--os-partition` | partition numbers, default 1 and 2 |
| `--osloader`, `--winnt`, `--options`, `--identifier` | the environment values |
| `--disk` | the Open Firmware path to set as `bootpath` |
| `--vrdebug` | the veneer's trace bitmask — `0x2000` prints the loader's argv, `0x1000` every read |
| `--bp ADDR[:COND]` | a diagnostic breakpoint; every hit dumps the exception and call registers |
| `--watch ADDR` | log every 32-bit write to one address, with the writing PC |
| `--screenshot` | a PNG per progress point |

`--bp` with a condition is the tool for picking one event out of thousands:

```bash
--bp '0x300:machine.cpu.dar == 0xEE315C9C'
```

That is a conditional breakpoint on the data-fault vector, firing only for one address.
→ [Debugging recipes](Debugging-Recipes)

---

## 4. The patches, and why two of them are *restorations*

A disk boot needs the veneer patched — but it also needs two CD-era patches **undone**, which is
the least obvious part of this page.

| | |
|---|---|
| `OFClose` return slot | always needed; without it Open Firmware instances leak |
| `VrOpen`'s partition assembly | **restored to the shipped bytes.** The CD workaround forces raw opens to the whole device; an MBR disk needs `:N` |
| The boot-file path buffer | relocated, because the shipped buffer is 22 characters and ours is 24 — writing in place erases the argv table's `OsLoader` name that sits immediately after it |
| SCSI model string | so the miniport binds |

The second row is [ledger](Project-Ledger-of-workarounds) row 4 and the clearest illustration of
why that ledger exists: a firmware workaround is correct only for the media that produced it.

`mkbootscript.py` reads the shipped bytes for those two ranges out of **your** `VENEER.EXE`, which
is how the tool can be published without carrying Microsoft code — the same arrangement
`mkoem.py` uses for a CD image.

---

## 5. Reading the result

A successful boot looks like this, on the serial console:

```
HAL: halshinr 0.1 (HALSHINR-0.1-MARKER) for the Apple Network Server (phase 0)
HAL: boot device multi(0)scsi(1)disk(0)rdisk(0)partition(2)
HAL: nt boot path \WINNT\, setup block 00000000
HAL: 53 memory descriptors, 16384 pages
HAL: phase 0 done
Microsoft (R) Windows NT (TM) Version 4.0 (Build 1381: Service Pack 1).
HAL: 54M30 console 640x480, font 8x12, 80x40 chars, fb 81000000
HAL: module ntoskrnl.exe / hal.dll / symc810.sys / SCSIPORT.SYS / Disk.sys / ...
1 System Processor [64 MB Memory]
HAL: HalAssignSlotResources bus 0 dev 17 fn 0 -> 4 resources
HAL: ext int: events 00400000 ...
HAL: IoReadPartitionTable: 2 partitions, signature 4e544844
```

**`setup block 00000000` is the line that matters.** It means this is not Setup — it is `\WINNT`
starting as an installed system.

The `HAL: module …` list is also the most useful diagnostic output the machine produces, because
it gives you every driver's load address. Several debugging recipes start there.

---

## 6. Where it gets to today

On a clean image the boot runs through NT's I/O initialisation and on into user mode — and, from a
system Setup installed, into the **graphical second stage of Setup**, drawing at 640x480 on the
Cirrus. → [Status and roadmap](Project-Status-and-roadmap)

**If it stops on a driver instead**, like this:

```
STOP: c000026c {Unable to Load Device Driver}
\SystemRoot\System32\Drivers\Msfs.SYS could not be loaded.  Error Status was 0xc0000102
```

`0xC0000102` is `STATUS_FILE_CORRUPT_ERROR` and it is correct: that file's cluster chain is
shorter than its recorded size. This was **wall 50** — the HAL's `IoMapTransfer` promising the
SCSI chip a contiguous run across pages that were not, so one file's data landed on NT's cached
FAT page — and it is **fixed**. Seeing it now means the image was installed by a HAL predating the
fix, or was captured without running `--check`. Re-install; do not repair the file.
→ [Capturing the installed image](Emulator-Capturing-the-installed-image)

---

## Next

- [Iterating on the HAL](Emulator-Iterating-on-the-HAL) — changing the HAL and re-testing in
  minutes.
- [The NT boot chain](Theory-The-NT-boot-chain) — what each stage of that log is doing.
- [Decoding a bugcheck](Debugging-Decoding-a-bugcheck) — when it ends in a blue screen instead.

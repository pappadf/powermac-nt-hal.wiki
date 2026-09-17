# The ledger of workarounds

> **This page owns:** everything currently in the loop that is a *workaround* rather than a fix —
> grouped, explained, and with what would retire each one.

Nearly every page on this wiki has a sentence qualified by "…with one workaround still in the
loop". This is where those qualifications are cashed out.

The canonical, row-by-row list lives in
[**`STORY.md`**](https://github.com/pappadf/powermac-nt-hal/blob/main/STORY.md#the-ledger-of-workarounds)
and is updated as work happens; the numbering below matches it. This page adds what a flat table
cannot: *why* these particular compromises exist, what they have in common, and which of them are
merely untidy versus which are actually indefensible.

---

## Why a ledger exists at all

A project like this accumulates compromises faster than it accumulates code. Each one is entered
for a good reason, in the middle of chasing something else, and is then invisible — it works, so
nothing draws attention to it again. Six weeks later nobody remembers which parts of the system
are load-bearing and which are scaffolding.

Writing them down costs almost nothing and buys two things.

**The obvious one:** a published project needs to be able to say what it is actually claiming.
"NT boots on this machine" means something different if a dozen undocumented memory pokes are
holding it up, and readers are entitled to know which.

**The one nobody expects:** the ledger turns out to be a *debugging tool*. Twice, a wall was
solved not by new investigation but by reading the ledger's own rows back against a new
situation and noticing that one of them no longer held. A workaround is only correct in the
circumstances that produced it, and nothing in the code marks where those circumstances end —
so a list of them is a checklist for the next context.

Wall 46 is the example. A firmware patch entered for the **CD** made an **MBR hard disk**
unbootable; the symptom was a loader error about disk partition tables, and the cause was row 4
of this table, sitting in plain sight for three weeks.

---

## How to read it

Rows are numbered in the order they were entered and never renumbered. A retired row keeps its
number and is struck through, so that a reference from an old document still resolves.

The distinction that matters most is the third column. Some of these are untidy but harmless;
one of them defeats a check that is arguably correct, and is flagged as such wherever it appears.

---

## Group 1 — firmware patches (rows 1–5)

> **Changed 15 September 2026.** Rows 1–5 are no longer memory pokes.
> [`tools/mkveneer.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/mkveneer.py)
> writes them into `VENEER.EXE` itself, verifying each site's shipped word first and refusing an
> image the addresses were not derived from. They are still patches to a proprietary binary and
> still belong here — what changed is that they are bytes in a file rather than instructions a
> human types at Open Firmware, which is what `CHARTER.md` §3.1 asked for. A cold boot now needs
> only the four legitimate firmware steps.

The largest group, and all the same shape: small patches applied to `VENEER.EXE` **in memory at
load time**, never to the file. → [The veneer](Theory-The-veneer)

| # | What | Why it is not a fix |
|---|---|---|
| 1 | Two `nop`s for the veneer's `claim` failures | patches a Microsoft binary in memory |
| 2 | `OFClose` return-value slot, two words | same — fixes a genuine instance leak, but by patching |
| 3 | `partition(1)` and `:0` strings blanked | same |
| 4 | `VrOpen`'s partition branch `nop`ed | same — **and CD-only**, see below |
| 5 | Eleven bytes renaming the veneer's SCSI model | same |

These exist because Microsoft's ARC shim was written against firmware that behaves slightly
differently from Apple's. They are scripted and documented rather than typed by hand — see
[`tools/mkbootscript.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/mkbootscript.py)
— but "run these pokes before booting" is not an answer a published project can stand on.

**Row 4 deserves its own warning.** It forces raw partition opens down the whole-device route,
which is correct for a CD (Apple's Open Firmware answers `:N` on an ISO with the root directory)
and **exactly wrong for a hard disk**, where `:N` is the only thing that gives partition-relative
sectors. It is the clearest illustration of why this ledger is worth keeping.

**What would retire them:** a replacement for the veneer — an ARC implementation of our own, or
fixes accepted upstream. That is an open project and a large one.

---

## Group 2 — patches to the user's media (rows 7, 8, 10 — all retired)

**This group is empty.** Nothing is written to the distribution CD any more, in a delta or
otherwise.

| # | What it was | How it went |
|---|---|---|
| 8 | `TXTSETUP.SIF` and the `\PPC` directory record patched in the CD's copy-on-write layer | **retired 15 September 2026** — the boot floppy |
| 10 | A driver written over `\PPC\I8042PRT.SYS`, because `SETUPLDR` hardcodes that name | **retired 15 September 2026** — the ADB driver is offered under `[SCSI]` in `TXTSETUP.OEM`, the one OEM class `SETUPLDR` loads arbitrary drivers for |

Rows 8 and 10 went the same way: everything the project adds moved onto a 1.44 MB floppy that
Setup reads as an ordinary manufacturer-supplied support disk. The prediction below turned out
to be exactly right — it *was* the OEM driver-disk mechanism these patches had been imitating by
hand. → **[The boot floppy](Emulator-The-boot-floppy)**

Row 7 was in this group and was retired earlier: the HAL used to be delivered by overwriting
`HALEAGLE.DLL` and selected by picking *MOTOROLA PowerStack* at Setup's menu. That impersonated
another machine's HAL and broke the moment Setup tried to *install* it.
[`tools/mkoem.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/mkoem.py) replaced
it with a computer type and a filename of our own.
→ [Making an OEM CD](Emulator-Making-an-OEM-CD)

*(The line that stood here read: "**What would retire the rest:** a real OEM driver disk —
`winnt.sif` plus `txtsetup.oem` — which is exactly the mechanism these patches are imitating by
hand." It is left on the record because it was correct.)*

---

## Group 3 — the one that is not defensible (row 6)

| # | What | Why it is not a fix |
|---|---|---|
| 6 | `VideoPortVerifyAccessRanges` bypass — now a one-word patch to `VIDEOPRT.SYS` on the installed image rather than a memory poke | **defeats a correct conflict check**, and graphics-mode Setup currently depends on it |

Every other row here is inelegant. This one is different in kind: it makes a check return success
when the check is right.

`cirrus.sys` claims the legacy VGA aperture at `0xA0000` as system-physical memory. On a PC that
is reasonable. Here the PCI bridge does not forward CPU accesses to that address, and the address
is ordinary RAM — so NT's conflict scan rejects the claim, correctly. A diagnostic poke makes the
check return success anyway, and every video result on this project has been measured with it in
place.

It is flagged as indefensible wherever it appears, and retiring it is on the
[roadmap](Project-Status-and-roadmap) as its own item rather than as a cleanup.
→ [The NT video stack](Theory-The-NT-video-stack)

---

## Group 4 — missing platform facilities (rows 11, 12, 16)

| # | What | Why it is not a fix |
|---|---|---|
| 11 | `SYSTEMPARTITION` synthesised by the HAL from the loader's disk list | on real ARC hardware this is NVRAM, written by `ARCINST.EXE`; a HAL guessing it is policy in the wrong place |
| 12 | The ARC environment does not survive a reboot | it is plain memory in the HAL |
| 16 | The ARC environment injected into the veneer from outside at boot | a real machine reads it from NVRAM |

These three are one problem wearing three hats: **this machine has no ARC NVRAM.** Open
Firmware's own nvram is a different format with a different owner, so there is nowhere for boot
configuration to live. Setup writes it, the reboot loses it, and the installed system has to be
told from outside where its own operating system is.

**What would retire them:** an environment store backed by Open Firmware's nvram, or an
`ARCINST` equivalent for this machine. This is probably the single most valuable piece of
outstanding work, because it is what stands between "boots under a test rig" and "boots".
→ [ARC](Theory-ARC), [Booting the installed system](Emulator-Booting-the-installed-system)

---

## Group 5 — test-rig conveniences (rows 13, 14, 15)

| # | What | Why it is not a fix |
|---|---|---|
| 13 | Both partitions pre-created, so Setup never runs its own partition-creation path | dodges a `setupdd.sys` crash rather than fixing it |
| 14 | The disk spliced into the checkpoint's delta at run time | a property of the test rig, not of the machine |
| ~~15~~ | ~~`SYSTEM` and `DEFAULT` restored from their own `.SAV` copies~~ **retired (wall 50)** | the damage was a HAL bug, not a bad capture: `IoMapTransfer` promised the SCSI chip a contiguous run across pages that were not, so one file's data landed on NT's cached FAT page. Fixed in `dma.c`; installs verify clean and nothing needs repairing |

| 16 | `Services\i8042prt\Start` changed from `4` (disabled) to `1` on the installed hive | edits the registry Setup wrote, rather than finding out why Setup wrote it wrong. Without it the installed system has **no keyboard**: the driver file is correct and present, but the service never starts |
| 17 | `Services\kbdclass\Group` changed from `"Pointer Port"` to `"Keyboard Class"` | same. In NT's own `ServiceGroupOrder`, "Pointer Port" loads *before* "Keyboard Port", so the class driver initialises before the port driver it has to open exists |

**Rows 16 and 17, added 15 September 2026,** are the price of a working keyboard in GUI-mode
Setup, and they are suspicious as a pair. Text-mode Setup's hardware list reads *"Keyboard: XT,
AT, or Enhanced Keyboard (83-104 keys)"* and *"Pointing Device: Mouse Port Mouse"* — both of
which `TXTSETUP.SIF` maps to `i8042prt` — yet it writes the keyboard service disabled and the
keyboard class driver into a pointer group. Every **mouse** equivalent comes out correct. Two
wrong values, both keyboard, both from the same pass: that is specific enough to have one cause,
and finding it would retire both rows at once. Until then they are hand edits to a user's hive.

These are the least worrying: none of them is a claim about the hardware.

**Row 15 is retired, and it is worth saying why it was wrong.** It was entered believing the
image had been captured before NT flushed — the damaged files clustered alphabetically, exactly
as a snapshot taken mid-copy would. Capturing after a clean shutdown changed nothing; so did a
cache-coherency fix tried next. The cause was ours all along.
→ [Capturing the installed image](Emulator-Capturing-the-installed-image)

Row 13 is worth retrying: it was entered to dodge a crash that has since been fixed, so Setup's
own create-and-format path may now work.

---

## Group 6 — a binary we may not redistribute (row 9)

| # | What | Why it is not a fix |
|---|---|---|
| 9 | `usbadb.sys`, borrowed from another project | GPL-2.0 with no published source, so GPL §3 cannot be satisfied |

The keyboard works, but through a driver this project may **run and read locally and must never
redistribute**. That is a licensing fact, not a technical one, and it means the current setup
cannot be handed to someone else complete.

**What would retire it:** our own ADB port driver. The HAL half of the interface already exists,
so this is a driver-writing job rather than a research one.
→ [Provenance and credits](Project-Provenance-and-credits)

---

## What has been retired

Kept visible, because a ledger that only grows teaches nothing.

| # | What it was | What replaced it |
|---|---|---|
| 7 | The HAL delivered by overwriting `HALEAGLE.DLL` and selected as *MOTOROLA PowerStack* | `tools/mkoem.py`: our own `[Computer]`, `[Hal.Load]` and `[hal]` entries, and `HALSHINR.DLL` by name (wall 44) |

One row retired out of sixteen is not a flattering ratio, and it is the honest one.

---

## Further reading

- [`STORY.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/STORY.md#the-ledger-of-workarounds)
  — the canonical table, and the wall each row came from.
- [Status and roadmap](Project-Status-and-roadmap) — which of these are blocking what.
- [Reference: veneer patch catalogue](Reference-Veneer-patch-catalogue) — group 1 with addresses.

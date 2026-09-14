# Media you must supply

> **This page owns:** the files this project cannot distribute, what each is for, and how to
> check you have the right one.

Nothing copyrighted ships with this project, and that is not a matter of caution — it is the
rule the project is built around. Four things have to come from your own legally obtained copies.

| | What it is | Where it is used |
|---|---|---|
| **ANS ROM** | Apple's Open Firmware 2.26NT for the Network Server | every run; the emulator boots it |
| **NT 4.0 PowerPC CD** | the installer | [Running text-mode Setup](Emulator-Running-text-mode-Setup) |
| **A staging disk** | a raw image carrying `VENEER.EXE` where the ROM expects it | getting to an ARC prompt at all |
| **A disk for NT** | a raw image, 512 MB or more | the install target |

---

## The rule, stated once

The repository contains **no** ROMs, CD images, disk images, Microsoft binaries or vendor PDFs,
and it never will. `.gitignore` carries patterns for all of them as a backstop, but the backstop
is not the policy —
[`CONTRIBUTING.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/CONTRIBUTING.md) is.

Two consequences worth understanding rather than just obeying:

**Tools patch copies, never originals.** Everything here that "modifies the CD" writes into a
copy-on-write layer or a working copy. Your media is not altered.
→ [Checkpoints and deltas](Emulator-Checkpoints-and-deltas)

**One borrowed binary may be run but not passed on.** The keyboard currently depends on a driver
from another project which is GPL-2.0 with no published source, so the licence's source-offer
requirement cannot be satisfied by redistributing it. This project runs it and reads it; it does
not ship it, and neither should you. → [The ledger](Project-Ledger-of-workarounds), row 9.

---

## 1. The ROM — Open Firmware 2.26NT

The Network Server's firmware. It is what brings the machine up, and it is the *real* Apple
firmware — not an emulator reimplementation — which is why so much of this wiki is about
[Open Firmware](Theory-Open-Firmware)'s actual behaviour rather than a specification.

ROM dumps were recovered and published by the community; the
[TinkerDifferent thread](https://tinkerdifferent.com/threads/apple-network-server-macos-based-roms-found.4756/)
is the origin and the place to look.

**Checking you have the right one:**

```bash
md5sum ans-2.26NT.rom
# ad405e01c663340c479668c70f741f1b   ← the one used throughout this project
```

Other ANS ROM revisions exist. Nothing here has been tested against them, and the version
matters: the veneer patch addresses on
[Reference: veneer patch catalogue](Reference-Veneer-patch-catalogue) are specific to the
binaries this ROM loads.

## 2. The Windows NT 4.0 PowerPC CD

NT 4.0 was the last NT with a PowerPC edition, and the PowerPC build is a separate product from
the x86 one — an x86 NT 4.0 CD is no use here.

This project uses the **OEM 000-48303 (October 1996)** Workstation release.

```bash
md5sum nt-4.0-ppc.iso
# ab37556d72818ed082c1d01c2d7f1898
```

**Work on a copy.** The tools patch the CD image — adding a computer type of our own and putting
our HAL where Setup will find it — and although those patches go into a copy-on-write layer at
run time, several steps expect a working copy they may rewrite.

```bash
cp /path/to/original.iso tmp/nt-hal.iso
```

What gets patched, and why, is on [Making an OEM CD](Emulator-Making-an-OEM-CD).

### What is on it that matters

Three files from `\PPC` come up constantly on this wiki, and it is worth knowing they are yours,
on your disc, not something this project provides:

- **`VENEER.EXE`** — the ARC shim. → [The veneer](Theory-The-veneer)
- **`SETUPLDR`** — the loader, in installer form.
- **`HALEAGLE.DLL`** and its siblings — the shipped HALs, for IBM and Motorola machines. They are
  the only working examples of an NT PowerPC HAL in existence, and reading them is how a good
  deal of [the HAL contract](Theory-The-HAL-contract) was established.

## 3. The staging disk

A raw disk image with `VENEER.EXE` written at block `0x800`, which is where the ROM's loader is
told to read it from. This is what gets you from the firmware prompt to something that can load
NT at all.

`VENEER.EXE` comes off your own CD's `\PPC` directory.

## 4. A disk for NT

Any raw image of 512 MB or more. It needs a partition table and a FAT system partition before
Setup will start, which is a job for
[`tools/mkarcdisk.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/mkarcdisk.py) —
see [Preparing disks](Emulator-Preparing-disks).

---

## Also needed: a toolchain

Not media, but in the same category of "supply your own":

| | |
|---|---|
| `clang-18`, `lld-18` | to build the HAL. Any recent LLVM works |
| `gcc`, `python3` | to build the emulator and run the tools |

There is **no Microsoft toolchain, header or import library** anywhere in this project's build.
→ [Building the HAL](Emulator-Building-the-HAL)

---

## A note on why the MD5s are here

Not as a distribution channel — they identify files rather than provide them. Firmware and
installer media of this age circulate in many variants, some subtly broken, and "which exact
image was this tested against" is a question every reproduction attempt eventually asks. Getting
a different answer from `md5sum` is the fastest possible explanation for a failure that would
otherwise look like a bug in the HAL.

---

## Next

- [Building the HAL](Emulator-Building-the-HAL)
- [Preparing disks](Emulator-Preparing-disks)
- [Making an OEM CD](Emulator-Making-an-OEM-CD)

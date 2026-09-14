# Real hardware: what would have to change

> **This page owns:** the parts of the current setup that exist only because it runs under an
> emulator.

A useful way to read [the ledger of workarounds](Project-Ledger-of-workarounds) is as a list of
things that would have to be answered differently on metal. Several rows are exactly that.

---

## 1. The ARC environment has nowhere to live

**Today:** ten variables are written into the veneer's own table from outside, at the moment the
loader first asks for one — by a debugger, from the host.

**On real hardware** there is no such lever. The machine must find its own boot settings.

This is the largest single gap. The options:

- **Back the ARC environment with Open Firmware's nvram.** The formats differ, so this means a
  translation layer — read ARC variables out of an Open Firmware nvram partition and serve them
  through the ARC interface. Nobody has written it.
- **An `ARCINST` equivalent** that writes them in a form the veneer can find.
- **Bake them into the boot chain** — a patched veneer, or a loader of our own with the values
  compiled in. Crude, but it would boot.

→ [ARC](Theory-ARC) §6, ledger rows 11, 12, 16

## 2. The veneer patches

**Today:** five small patches are applied to `VENEER.EXE` in memory, by the debugger, before `go`.

**On real hardware** you would need either a patched copy of the veneer on the boot medium — which
raises the redistribution question, since it is Microsoft's binary — or an Open Firmware script
that applies them, or a replacement for the veneer altogether.

The last is the real answer and the largest piece of work on the project's horizon.

→ [Reference: veneer patch catalogue](Reference-Veneer-patch-catalogue), ledger rows 1–5

## 3. The video bypass

**Today:** a poke makes `VideoPortVerifyAccessRanges` return success.

**On real hardware** there is nothing to poke with. This one **must** be solved properly before a
real machine can complete an installation, which is part of why it sits at the top of the
roadmap. → [The NT video stack](Theory-The-NT-video-stack), ledger row 6

## 4. No checkpoints, no deltas, no second chances

**Today:** a failed experiment costs fifteen minutes and a checkpoint restore. Disks are
copy-on-write, so nothing is ever really damaged.

**On real hardware:** a cold boot each time, real writes to real disks, and no way to rewind. The
debugging loop changes character completely — which is an argument for doing as much as possible
in the emulator first, and for the serial console being the first thing that works.

→ [Checkpoints and deltas](Emulator-Checkpoints-and-deltas), ledger rows 13, 14, 15

## 5. Media, and getting it onto the machine

**Today:** ISO and disk images are attached by the emulator, and patched in a copy-on-write layer.

**On real hardware:** a real CD, burned from a patched image — which means the ISO must actually
be rebuilt rather than patched in place, and the patches must be applied for real.
`tools/mkoem.py` produces them as files precisely so this is possible, but nobody has burned one.

The staging disk carrying `VENEER.EXE` at a fixed block also has to exist physically.

→ [Media you must supply](Emulator-Media-you-must-supply)

## 6. Getting output at all

**Today:** the emulator's serial console is a Python API, and screenshots are a function call.

**On real hardware:** a serial cable, a terminal program, and the patience to read a boot log at
9600 baud. The HAL's framebuffer console would be the only other output, and it does not exist
until phase 1.

→ [Serial console](Hardware-Serial-console-setup)

---

## The shape of the problem

Of the six, **three are already known to need real solutions** for reasons unrelated to hardware —
the environment store, the veneer patches and the video conflict are all on the roadmap as work
worth doing anyway.

The other three are test-rig differences that would simply make everything slower and less
forgiving.

That is a reasonably encouraging balance: the hard parts of "make this work on metal" overlap
almost exactly with the hard parts of "make this a finished project".

---

## Next

- [What is known and unknown](Hardware-What-is-known-and-unknown)
- [Risks](Hardware-Risks)
- [The ledger of workarounds](Project-Ledger-of-workarounds)

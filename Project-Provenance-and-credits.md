# Provenance and credits

> **This page owns:** who this work stands on, and how every borrowed thing is recorded.

**This HAL would not exist without two people's published work.** That is not a courtesy at the
bottom of a page; it is the first thing the repository's README says, and it belongs here in the
same position.

---

## 1. `entii-for-workcubes` — the HAL this one learned its shape from

**Wack0 (Rairii)** — <https://github.com/Wack0/entii-for-workcubes> — GPL-2.0

The contract between the NT kernel and a PowerPC HAL is barely documented. The DDK names the
functions and says almost nothing about the order, the ownership or the invariants. `halartx` is
**a HAL that works**, with source, and reading it collapsed what would have been months of
guessing — probably several dead ends deep — into an afternoon.

What came from reading it:

- that the **HAL owns the IRQL**, and keeps it in the PCR,
- what **phase 0** must do before phase 1 exists,
- that external interrupts dispatch through the PCR's own routine table,
- the descriptor-call idea and the shape of the cache loops,
- the NT OEM font's layout, for the framebuffer console,
- and — worth as much as any of it — **which routines may be stubs**, which is the difference
  between a HAL that boots and one that stops with no diagnostic at all.

Every line here was written fresh, and nine of them came out identical anyway, because there is
only one correct way to check a PRCB version or seed a time increment.

Its `fpsidrv/` is also the intended template for a keyboard driver of this project's own.

## 2. `maciNTosh` and `maciNTosh-bandit` — Cuda and ADB, for this exact silicon

**Wack0 (Rairii)** — <https://github.com/Wack0/maciNTosh> — GPL-2.0
**MCJack123** — <https://github.com/MCJack123/maciNTosh-bandit> — GPL-2.0

Cuda over Grand Central's VIA, written down for **this machine's silicon** rather than something
adjacent. Because it exists, the Cuda handshake was never the unknown here — and that matters more
than it sounds. Getting a keyboard working still took five attempts, and **not one of them failed
on the protocol.** Every failure was a mistake of this project's own: interrupt ownership, calling
a driver's callback at the wrong IRQL, an alignment requirement, a checksum over a padded file, a
firmware poke lost in a rebuilt checkpoint.

**Credit where it divides**, because the file that was read is mostly the parent project's work:

- **Wack0 wrote the Cuda code and the HAL↔driver contract.** `inc/halpxi.h` — the three-function
  interface, and the only reason a keyboard driver could be talked to at all — is **byte-identical**
  between the two projects. Of the 268 substantive lines in the `pxi.c` that was read, **208 —
  95% — are identical** to maciNTosh's own.
- **MCJack123 is the reason it reached this machine.** The Bandit port is what moves Cuda to Grand
  Central `+0x16000`, this board's address — the ~5% that made the file usable here, and the work
  that showed ADB source for this chipset existed anywhere at all.

Both projects' ADB bus code in turn carries Open Hack'Ware BIOS ADB support (Jocelyn Mayer, Stefan
Reinauer, GPL-2.0), named here for completeness.

---

## 3. How provenance is recorded

[`PROVENANCE.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/PROVENANCE.md) has **one row
per file or function that is not original work**, recording where it came from, under what licence,
and how much was taken — verbatim, adapted, or rewritten from reading.

Three rules make it worth having:

**The row goes in the same commit as the code.** Never reconstructed afterwards, because a
reconstruction is a guess.

**A pull request that adds code without a row is not merged.** This is not bureaucracy: the
project's licence is *derived* from that table, so a missing row makes the licence of the whole
work unknowable.

**Rows are append-only.** Removing borrowed code adds a new row saying so; it does not delete the
old one.

[`NOTICE`](https://github.com/pappadf/powermac-nt-hal/blob/main/NOTICE) is the human-readable
version — which facts came from which file, named individually.

---

## 4. Licensing, and why

**GPL-2.0-only.**

Not a preference — a consequence. The IRQL model, the interrupt dispatch, the clock, the phase
ordering and the descriptor-call idea were all learned by reading GPL-2.0 source. No lines were
copied, but *the shape* came from there, and that is a derivation. Recording it properly and
licensing accordingly is the least this project owes the people whose work it read.

---

## 5. What is read but never redistributed

An important distinction that the licences force:

> **The GPL governs distribution, not use.** Running a binary locally to learn an interface is
> unrestricted. Shipping it is a different act entirely.

| | Why it is not here |
|---|---|
| maciNTosh's NT binaries (`halgoss.dll`, `usbadb.sys`, …) | GPL-2.0 **with no published source**, so §3's source-offer requirement cannot be satisfied. Reading one locally is fine and is what the provenance rows record; redistributing one is not |
| Microsoft's binaries, headers and import libraries | proprietary. This project's build does not need them, and deliberately does not vendor the DDK |
| Apple, Symbios, Motorola, Cirrus documentation | proprietary. Cited by chapter and section, never reproduced |
| ROMs, CD images, disk images | yours to supply |

**Nothing in this repository is derived from leaked Windows NT source code**, and those trees are
not consulted. If you have seen them, you cannot contribute to the files they would inform.
→ [Contributing](Project-Contributing)

One consequence is currently a real limitation: the keyboard depends on a binary this project may
run but not pass on, so the working setup cannot be handed to someone else complete. That is
[ledger](Project-Ledger-of-workarounds) row 9, and a port driver of our own is what retires it.

---

## 6. Everything else

The rest is original work of this project, written from hardware documentation, the observed ARC
tree, and behaviour watched under a debugger: Grand Central interrupt dispatch, Bandit
configuration space and bus address translation, the Cirrus 54M30 console, the partition table,
the ARC environment, the ESCC console, the machine-check handler, and the build tooling.

`tools/ppcdis.py` is the author's own PowerPC disassembler, written originally for reading an AIX
kernel extension and relicensed here with the rest of the tools.

---

## 7. Authorship

[`AUTHORS`](https://github.com/pappadf/powermac-nt-hal/blob/main/AUTHORS) is the human-readable
index; git history is authoritative.

The project also states plainly that the work has been done **with the assistance of Anthropic's
Claude**, directed and reviewed by the credited contributor — and `PROVENANCE.md` records it per
row rather than only in the abstract.

---

## To Wack0 and MCJack123

> You published work you did not have to publish, for machines almost nobody still runs, and it is
> the reason Windows NT now boots on an Apple Network Server.

Wack0's name is on both halves of the debt: the HAL this one learned its shape from, and the Cuda
code it learned the keyboard from. MCJack123's is on the port that brought the second one within
reach.

If you find this project useful, those two are where the credit belongs.

---

## Further reading

- [`PROVENANCE.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/PROVENANCE.md) — the
  row-by-row log.
- [`NOTICE`](https://github.com/pappadf/powermac-nt-hal/blob/main/NOTICE) — the same, in prose.
- [Contributing](Project-Contributing) — the rules that keep it accurate.

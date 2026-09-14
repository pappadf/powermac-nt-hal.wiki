# Little-endian PowerPC

> **This page owns:** what it means to run a 604 little-endian, and why it touches every device
> access, every DMA transfer, every debugging tool and your compiler.

PowerPC is a big-endian architecture that can be made little-endian. Windows NT uses that mode.
The way the 604 implements it is **not** by swapping data on the way past — it is by rearranging
addresses — and once you know that, a whole category of otherwise inexplicable bugs becomes
obvious.

If you take one thing from this page, take the table in §2.

---

## 1. Why NT runs little-endian at all

NT was an x86 operating system that was ported outward, and a great deal of it — file formats,
on-disk structures, the PE executable format, the registry — is little-endian by definition.
Rather than byte-swap all of that on every RISC port, Microsoft ran the processors in
little-endian mode where one existed.

On this machine it is turned on in Open Firmware:

```forth
little-endian? true
```

followed by a reboot. From that point everything — the firmware, the veneer, the loader, NT — runs
with `MSR[LE]` set. At the firmware prompt afterwards, `MSR` reads `0x1B071`.

---

## 2. Address munging: the whole idea

The 604 does not reverse bytes. It **reverses their positions within each aligned doubleword**, by
transforming the address of every access:

| Access size | Address transform |
|---|---|
| byte | `A ^ 7` |
| halfword | `A ^ 6` |
| word | `A ^ 4` |
| doubleword | `A` (unchanged) |

So a program that stores a byte to address `0x1000` causes a write to physical `0x1007`. A word
written to `0x1000` lands at physical `0x1004`.

From *inside* the program this is invisible and correct: write a byte, read it back, you get your
byte. The trouble is everything outside the CPU.

### Two consequences to internalise

**Anything that reaches memory without going through the CPU must agree.** A DMA engine writing
"byte 0 of the buffer" must write the byte the CPU will read as byte 0 — which is at a different
physical address. On this machine the PCI bridge has an **endian bit** that reverses its byte
lanes so that DMA and memory-mapped I/O both land where the little-endian CPU expects.

**Anything that reads memory from outside must un-munge.** Your debugger is outside.

---

## 3. What this means for MMIO

A device register at physical `0xF3000000` is not reached by a load from `0xF3000000` in the naive
sense — the access is munged, and the bridge un-munges it, and the two have to cancel. On this
machine they do, because the Bandit bridges are configured with their endian bit set.

Practical rule for HAL code: **write MMIO accesses normally** and let the hardware agree. The
place you must think about munging is not device registers but *tools*.

Where it does bite in code is **width**. A byte access and a word access to the same address go to
different physical places, so a register that is documented as a byte must be accessed as a byte.
Letting the compiler widen one into the other is a real bug, which is §5.

---

## 4. What this means for your debugger

This is where hours go.

The emulator shell's memory access is **physical and unmunged**. Reading the guest's memory
therefore needs the transform applied by hand:

```
guest word at A        →  machine.memory.peek.l(A ^ 4)
guest byte at A        →  machine.memory.peek.b(A ^ 7)
```

So a patch documented as "the instruction at image `0x54748`" is written:

```
machine.memory.poke.l 0x5474c 0x4086003c
```

Reading that poke address as though it were the guest address will send you chasing an off-by-four
that does not exist. It has happened on this project more than once.

**And the processor's own registers lie too.** `DAR` — the address a faulting access referenced —
is reported **munged**. So is the address NT prints in a `0x50` bugcheck's first parameter. An
investigation that ends with "the arithmetic is four bytes out and I cannot see why" is almost
always this:

```
reported 0xEE315C98   ^ 4   →   actually 0xEE315C9C
```

→ [When your instrumentation lies](Debugging-When-your-instrumentation-lies)

---

## 5. What this means for your compiler

The 604 in little-endian mode **faults on a misaligned access** rather than fixing it up in
hardware. A 32-bit field at an address that is 2 mod 4 raises an alignment exception:
`STOP 0x1E (0x80000002)`, `STATUS_DATATYPE_MISALIGNMENT`.

Plenty of structures NT cares about have misaligned fields — an MBR partition entry's 32-bit
fields sit at `+8` and `+12` inside a 16-byte record starting at `0x1BE`, so they are never
aligned. The obvious defence is to assemble them a byte at a time.

**The compiler will undo that.** In three different ways, all of which this project hit.

### Shape 1 — the little-endian load fold

```c
value = p[0] | (p[1] << 8) | (p[2] << 16) | (p[3] << 24);
```

clang recognises this idiom and folds it into a single `lwz` — the precise instruction the
byte-at-a-time code existed to avoid. It is not wrong in general: it cannot see that the pointer
is misaligned, and LLVM's PowerPC target assumes misaligned access is allowed.

**Fix:** `const volatile UCHAR *` on the accessor. `volatile` forbids the fold.

### Shape 2 — the store merge

```c
strcpy(dst + 30, "partition(1)");
```

LLVM merges adjacent byte stores into wider ones whenever it can prove they are adjacent — which
makes *any* string copy a candidate. This is worse than shape 1 because it is not confined to one
recognisable idiom, so `volatile` becomes whack-a-mole.

**Fix — global, in the Makefile:**

```
-mllvm -combiner-store-merging=false
```

`+strict-align` does not help: LLVM's PowerPC target does not plumb it through to this transform.
`-fno-builtin` does not either. The cost of turning the combine off is irrelevant for a HAL.

### Shape 3 — the byte-reversed load

```c
value = (p[0] << 24) | (p[1] << 16) | (p[2] << 8) | p[3];   /* big-endian assembly */
```

folds into a single **`lwbrx`** — load word byte-reversed. Same fault, and **the Makefile flag
does not cover it**, because that flag is a *store* combine and this is a *load*.

**Fix:** `volatile` at the point of access, as in shape 1.

### The lesson, stated once

**"I wrote it byte at a time" is not a guarantee of anything.** The compiler is entitled to undo
it in both directions, and a global flag that covers one direction reads like a global flag that
covers the problem. It does not — and the half it misses is the half you will write next. Shape 3
appeared weeks after shapes 1 and 2 were fixed, in new code, for exactly that reason.

---

## 6. How to check a build is clean

One command, and it should print nothing:

```bash
llvm-objdump -d build/hal.elf | grep -E 'lwbrx|stwbrx|lhbrx|sthbrx'
```

That catches shape 3 across the whole image. Shapes 1 and 2 are caught by the flag and by
`volatile` respectively, and by testing — but the grep is the only one of the three that gives you
a definitive answer for free, so run it after any change that assembles multi-byte values by hand.

→ [Building the HAL](Emulator-Building-the-HAL)

---

## 7. The emulator side

Little-endian mode is not something an emulator gets for free. Granny Smith needed:

- `MSR[ILE]`/`MSR[LE]`, the fetch and data address munge, and `MSR[LE]` copied from `ILE` on
  exception entry;
- **Bandit byte-lane reversal** — the endian bit in the bridge's mode-select register;
- and, subtly, **the bridge's own configuration ports reverse with the lanes**, or PCI
  configuration space reads back byte-swapped and no device is ever identified.

All three are on the branch this project is developed against, and without the first of them the
firmware's little-endian reboot produces a CPU that fetches garbage — with no message connecting
the symptom to the cause.
→ [Getting Granny Smith](Emulator-Getting-Granny-Smith)

---

## Further reading

- [The NT PowerPC ABI](Theory-The-NT-PowerPC-ABI) — the other half of "your compiler does not know
  this target".
- [When your instrumentation lies](Debugging-When-your-instrumentation-lies) — the munged-register
  traps, collected.
- [`STORY.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/STORY.md) walls 33, 34 and 42
  — the three shapes, as they actually happened.

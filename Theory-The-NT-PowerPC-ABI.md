# The NT PowerPC ABI

> **This page owns:** function descriptors, the TOC register, and who owns each byte of a stack
> frame across the kernel/HAL boundary.

If you are compiling code that the NT kernel will call — a HAL, a driver, anything — **read this
page before you write a line of it.** Getting the ABI wrong does not produce a compile error or
a clean failure. It produces a machine that boots, runs for several minutes, and then dies
somewhere unrelated, days later, in someone else's driver. This project shipped such a bug for
five days without noticing.

Nothing here is exotic. It is the AIX-family PowerPC convention, which Microsoft adopted. The
trouble is that a modern cross-compiler targeting PowerPC will emit the **SVR4** convention
instead, and the two are similar enough to work most of the time.

---

## 1. A function pointer is not an address

On most architectures, a pointer to a function is the address of its first instruction. On NT
PowerPC it is not. It is the address of a **function descriptor**: a two-word structure.

```
descriptor:
    +0   entry      address of the first instruction
    +4   toc        the value register r2 must hold while that function runs
```

So calling through a function pointer is a three-step dance, not a branch:

```asm
    lwz   r0, 0(r11)      ; entry
    mtlr  r0
    lwz   r2, 4(r11)      ; the callee's TOC
    blrl                  ; branch to link register, and link
```

You will see exactly this shape everywhere in NT PowerPC binaries, and the moment you recognise
it, a lot of otherwise baffling disassembly becomes readable.

**Why it exists** is the subject of the next section.

### What this means in practice

Anything that hands a function to the kernel must hand it a *descriptor*, not a code address.
That includes:

- every entry in the HAL's export table,
- the interrupt-dispatch routines the HAL installs in the PCR,
- any callback passed to a kernel routine.

In this project the macro `DEFINE_DESC(f)` builds one, and
[`tools/mkstubs.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/mkstubs.py)
generates one per export.

---

## 2. r2, the TOC, and why modules cannot share it

PowerPC instructions are 32 bits wide, so an address constant does not fit in one. Rather than
build every address with a two-instruction sequence, the convention gives each module a **table
of contents**: an array of pointers, with register **r2** holding its anchor. A global is then
one instruction away:

```asm
    lwz   r11, -32360(r2)      ; load a pointer out of this module's TOC
```

The displacement is a signed 16-bit field, so a TOC covers 64 KB, and the anchor conventionally
sits in the middle of the table so that both halves are reachable.

The consequence that matters: **r2 is per-module, and it must be correct for whichever module is
currently executing.** `ntoskrnl.exe`, `hal.dll` and every driver have different TOCs. Crossing a
module boundary therefore means changing r2 — and changing it back afterwards.

That is what the descriptor's second word is for, and it is why a function pointer has to carry
two values.

---

## 3. Crossing a module boundary

When a driver calls a function in another module, the compiler does not emit the descriptor dance
inline. It emits a call to a small **import glue stub** at the end of the module's code, one per
imported function:

```asm
stub_for_SomeFunction:
    lwz    r11, -32360(r2)   ; (1) this module's TOC -> the IAT slot for the callee
    lwz    r12, 0(r11)       ; (2) the callee's entry point
    stw    r2,  4(r1)        ; (3) save OUR TOC in OUR OWN caller's frame
    mtctr  r12
    lwz    r2,  4(r11)       ; (4) load the CALLEE's TOC
    bctr                     ; (5) tail-jump; the callee returns straight to our caller
```

Read step (3) carefully, because everything in §5 depends on it. The stub saves the *calling
module's* r2 into the stack at **`4(r1)`**. After the call returns, the caller restores it:

```asm
    bl     stub_for_SomeFunction
    lwz    r2, 4(r1)         ; put our own TOC back
```

This is the single most important fact on this page. **On NT PowerPC, `4(r1)` in a frame belongs
to the caller's saved TOC.** It is written by the glue and read back by the caller, and a callee
that touches it destroys its caller's ability to find its own globals.

---

## 4. The stack frame, byte by byte

A PowerPC stack grows down, and `r1` points at the current frame. The first bytes of a frame are
a **linkage area** that the *callee* is allowed to write into — that is the part people get
wrong, because it means a function scribbles on memory owned by its caller, by design.

On NT PowerPC the layout a callee may use in its caller's frame is:

| Offset from `r1` | Owner / purpose |
|---|---|
| `0` | back chain — pointer to the previous frame |
| `4` | **saved TOC** — written by import glue, restored by the caller |
| `8` | a second save slot; NT callees use it for their own incoming r2 |
| `12`–`23` | reserved |
| `24`–`55` | **parameter home area** — where a callee may spill the arguments it received in r3–r10 |

Microsoft's own code demonstrates the convention exactly. Here is the start of `KeBugCheckEx` in
`ntoskrnl.exe`:

```asm
    stw    r21,-44(r1)     ; non-volatile registers saved BELOW r1, not in the linkage area
    mfspr  r21,lr          ; the return address goes into a callee-saved REGISTER
    ...
    stw    r2,8(r1)        ; its own incoming TOC at 8(r1) -- note: 8, not 4
    stwu   r1,-736(r1)     ; and only now is a frame allocated
```

Two things to take from it: **the link register is saved into a register, not into the caller's
frame**, and when a TOC is saved it goes to `8(r1)`. Nothing but the import glue ever writes
`4(r1)`.

---

## 5. Where SVR4 disagrees — and what it costs

Now the trap. This project compiles with `clang --target=powerpcle-unknown-linux-gnu`, which
emits the **SVR4** convention. SVR4 also has a linkage area, also has a back chain at `0`, and
also lets a callee write into its caller's frame. But it assigns `4(r1)` to something else
entirely: **the link-register save slot.**

So a perfectly correct SVR4 prologue looks like this —

```asm
HalGetBusDataByOffset:
    mflr   0
    stwu   1, -48(1)
    stw    0, 52(1)        ; 52 = 48 + 4, i.e. 4(caller's r1)
```

— and that last instruction writes our return address over **the caller's saved TOC**.

The failure that results is worth walking through, because it is entirely typical of how ABI bugs
present.

1. A video miniport calls the HAL through its import glue. The glue saves the miniport's TOC at
   `4(r1)` and jumps to us.
2. Our prologue overwrites that word with our return address.
3. We do our job correctly and return.
4. The miniport executes `lwz r2, 4(r1)` and loads **a code address** into its TOC register.
5. Nothing happens. r2 is only used on the *next* TOC-relative access.
6. On the next loop iteration the miniport calls another imported function. The glue's first
   instruction is `lwz r11, -32360(r2)` — which now reads an address 32 KB below a code address,
   outside the module, unmapped.
7. `STOP 0x50 PAGE_FAULT_IN_NONPAGED_AREA`, in a driver that did nothing wrong, several calls
   after the HAL that broke it had returned.

The distance between cause and symptom is the whole difficulty. The fault was in a **Matrox**
miniport that NT was merely probing, in code that had no relationship to anything the HAL does.

### The fix

Never let kernel-called C code see the kernel's frame. Interpose an assembly thunk that
establishes a frame of its own first:

```asm
xthunk_F:
    mflr   0
    stwu   1, -64(1)       ; our own frame FIRST
    stw    0, 60(1)        ; the return address goes inside it
    bl     F               ; F's SVR4 prologue now writes 4(THIS frame) -- harmless
    lwz    0, 60(1)
    addi   1, 1, 64
    mtlr   0
    blr
```

Sixty-four bytes is chosen so that the whole NT linkage area and parameter home area fall inside
the thunk's frame, where nothing reads them.

This project applies it in two places: every export descriptor points at a thunk
([`tools/mkstubs.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/mkstubs.py)),
and `DEFINE_DESC` does the same for the descriptors the kernel calls directly.

**The mirror image needs the same treatment.** When *our* code calls *into* the kernel, the NT
callee will write `4(r1)`, `8(r1)` and `24`–`55` of our frame — which SVR4 has given to our
locals. So calls outward also go through a thunk with a 64-byte frame
(`hal_import_call` in
[`src/thunk.S`](https://github.com/pappadf/powermac-nt-hal/blob/main/src/thunk.S)). That half was
written early and correctly. The export half was missed for five days, which is the lesson: an
ABI seam has **two** directions, and fixing one does not protect the other.

---

## 6. Arguments and return values: two opposite rules for the same type

PowerPC passes integer arguments in r3–r10 and floating-point in f1–f8. Beyond that, two rules on
this boundary are worth memorising because they contradict each other.

### 64-bit values are passed by value, in a register pair

`LARGE_INTEGER` and `PHYSICAL_ADDRESS` — which the DDK declares as a union — are passed as a
**register pair, low word first, aligned to an odd register**. An SVR4 compiler passes a union by
*pointer*, so declaring them the DDK way shifts every subsequent argument by one register.

The symptom was a bugcheck inside `HalTranslateBusAddress` where the "AddressSpace pointer"
argument arrived as `0x00000004`. The fix is to declare them as plain 64-bit scalars.

### …but 64-bit values are *returned* through a hidden pointer

Microsoft's PowerPC compiler returns every structure — eight bytes included — through a **hidden
first argument in r3**. The real arguments start at r4.

Both halves were verified from Microsoft's own binaries rather than guessed:
`SCSIPORT.SYS` calls `IoMapTransfer` with r3 pointing at a stack slot it reads the result out of
afterwards, and `MmGetPhysicalAddress`'s first instruction stores its `VirtualAddress` argument
from **r4**.

So any routine on this boundary that appears to "return a `LARGE_INTEGER`" must be written as a
**void** routine taking an out-pointer first. Getting this wrong is quiet: for the whole early
life of this project, `KeQueryPerformanceCounter` was returning the *frequency* where the counter
belonged, and nothing complained.

---

## 7. A checklist for a non-Microsoft toolchain

If you are building NT PowerPC code with clang, gcc or anything else that is not Microsoft's
compiler, verify each of these deliberately:

- [ ] Every function the kernel can call is reached through a **descriptor**, not a code address.
- [ ] Every such descriptor points at a **thunk that takes its own frame**, not at the C function.
- [ ] Every call **into** the kernel goes through a thunk with at least a 64-byte frame.
- [ ] No routine on the boundary returns a struct or a 64-bit scalar by value; they take an
      out-pointer in r3.
- [ ] `LARGE_INTEGER`/`PHYSICAL_ADDRESS` arguments are declared as 64-bit **scalars**, not unions.
- [ ] Structures shared with the kernel are packed as NT packs them — `CM_PARTIAL_RESOURCE_DESCRIPTOR`
      is 16 bytes, and a `_Static_assert` is cheaper than the bugcheck.
- [ ] If you are little-endian, everything on
      [Little-endian PowerPC](Theory-Little-endian-PowerPC) applies too.

A useful habit: after a build, disassemble a few exported functions and look at the first four
instructions. If any of them stores to a positive offset from the *incoming* `r1`, you have a
frame-ownership bug waiting.

---

## Further reading

- [The HAL contract](Theory-The-HAL-contract) — what the kernel expects functionally, as opposed
  to mechanically.
- [Decoding a bugcheck](Debugging-Decoding-a-bugcheck) — how the `0x50` above was traced back to
  its cause.
- [`docs/2026-09-14-the-toc-slot.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/docs/2026-09-14-the-toc-slot.md)
  — the full investigation, with the register dumps.
- [`STORY.md`](https://github.com/pappadf/powermac-nt-hal/blob/main/STORY.md) walls 11, 12, 13
  and 49 — the four times this ABI bit.

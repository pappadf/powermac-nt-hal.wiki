# Iterating on the HAL

> **This page owns:** the edit–build–test loop, once an installed system exists. This is what
> everything after the first install depends on.

```bash
make                                                    # rebuild
python3 tools/fatput.py tmp/nt-installed.img 1 \
        '\OS\WINNT40\HAL.DLL' build/hal.dll             # install it
python3 tools/run-boot.py tmp/boot.gs tmp/nt-installed.img --log tmp/boot.log
```

Three commands, about fifteen minutes end to end, and **no re-running Setup**. Before this loop
existed, testing a HAL change against an installed system meant a one-hour install.

---

## 1. Why it is not obvious

The HAL Setup copies lives on the **system partition**, at `\OS\WINNT40\HAL.DLL` — not in
`\WINNT\SYSTEM32` where you might look for it. That is the ARC convention: the loader takes the
HAL from its own directory, because both have to be reachable before any NT filesystem driver
exists. → [The NT boot chain](Theory-The-NT-boot-chain) §2.5

So updating it means writing into a FAT16 partition inside a raw disk image, from the host, with
nothing mounted.

**And a rebuilt HAL is almost never the same size as the old one.** That rules out a naive
overwrite: FAT allocates in clusters, the directory entry records a size, and a larger file needs
more clusters linked into its chain. `fatput.py` grows and shrinks the chain and updates the
directory entry, which is what makes the loop possible at all.

---

## 2. The tools

Three small tools, all reading and writing FAT16 from the host — `mount -o loop` is not available
in a container and `mtools` is not a dependency worth adding.

| | |
|---|---|
| [`fatls.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/fatls.py) | list the partitions and walk their directories |
| [`fatcat.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/fatcat.py) | extract one file |
| [`fatput.py`](https://github.com/pappadf/powermac-nt-hal/blob/main/tools/fatput.py) | replace one file, resizing its cluster chain |

```bash
python3 tools/fatls.py tmp/nt-installed.img | head
```

```
=== partition 1: type 0x06, LBA 4096, 65536 sectors (32 MB) ===
   'FAT16' label 'ARCSYSTEM'  1 sec/cluster  256 sec/FAT
       45056  \OS\WINNT40\HAL.DLL
      161792  \OS\WINNT40\VENEER.EXE
      441856  \OS\WINNT40\OSLOADER.EXE
```

---

## 3. Verify what you installed

Worth doing at least once, and any time a result surprises you — it takes a second and rules out
a whole class of confusion:

```bash
python3 tools/fatcat.py tmp/nt-installed.img 1 '\OS\WINNT40\HAL.DLL' /tmp/readback.dll
cmp build/hal.dll /tmp/readback.dll && echo "the disk has the HAL you built"
```

"Is the machine actually running the code I just wrote?" is a question that costs nothing to
answer and a great deal to assume.

---

## 4. Work on a copy

`fatput.py` writes in place. Keep a known-good image and iterate on a copy:

```bash
cp --sparse=always tmp/nt-installed.img tmp/nt-work.img
```

`--sparse=always` matters more than it looks: these images are 512 MB but mostly zeros, and a
sparse copy takes tens of megabytes rather than half a gigabyte. With a dozen experiments in
flight that is the difference between comfortable and out of disk.

---

## 5. When you must re-run Setup instead

The loop above replaces the HAL. It does not replace anything Setup *decided*. Re-install if you
have changed:

- **which drivers are boot-start**, or anything else in the registry `SYSTEM` hive,
- **the HAL's exported interface** in a way that changes what NT binds to it,
- the partition layout,
- anything on the CD that Setup copies.

A useful rule of thumb: if the change is inside `hal.dll`, use the loop. If it changes what Setup
would have *done*, re-install.

---

## 6. Keep the OEM CD in step

A HAL whose size has changed invalidates the CD's directory record, because that record carries
the length Setup uses for its post-copy checksum. It costs one command, so make it reflexive:

```bash
make && python3 tools/mkoem.py tmp/nt-hal.iso build/hal.dll --out-dir tmp/hal
```

Skip it and the *next* install — not this boot — fails with a message about a file not being
copied correctly, which sounds like a media problem.
→ [Making an OEM CD](Emulator-Making-an-OEM-CD)

---

## 7. A second-order effect worth knowing

Changing the HAL's size **moves every driver loaded after it**. The `HAL: module …` lines in any
boot log show this directly:

```
HAL: module hal.dll     at 80647000 size 0000f000
HAL: module VIDEOPRT.SYS at 80705000 size 00007720
```

Anything that hard-codes a runtime address in another module — a diagnostic breakpoint, a poke —
is invalidated by a HAL rebuild. This is the most likely reason a previously working command
stops working after an unrelated change, and the fix is to recompute the address from the module
list rather than to copy it from an older command.
→ [Debugging recipes](Debugging-Recipes)

---

## Next

- [Booting the installed system](Emulator-Booting-the-installed-system)
- [Decoding a bugcheck](Debugging-Decoding-a-bugcheck)
- [Building the HAL](Emulator-Building-the-HAL)

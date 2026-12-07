# rm486ucode — a clean-room microcode for the z486 CPU

![version](https://img.shields.io/badge/version-1.0-blue) [![license](https://img.shields.io/badge/license-GPL--3.0--or--later-green)](LICENSE)

A control store image and the two decoder entry tables for **z486**, a 486-class
x86 CPU core, written from scratch. They go into the bitstream: the core that
uses them needs no microcode file on the SD card.

**It was written for one core: [rm-FMTownsIIMX_MiSTer](https://github.com/rmonic79/rm-FMTownsIIMX_MiSTer),
the Fujitsu FM Towns II MX core for MiSTer.** It was verified on the z486 of that
core and it is used there. How it behaves anywhere else is not known.

z486 was made to run on a microcode that its open license does not cover, so a
core cannot ship it. rm486ucode replaces it, and was written without ever
looking at it (§6). In these pages that microcode is the *reference microcode*.

---

## Contents

1. [What is in it](#1-what-is-in-it)
2. [What it needs](#2-what-it-needs)
3. [How the core uses it](#3-how-the-core-uses-it)
4. [Status](#4-status)
5. [Verification](#5-verification)
6. [How it was written](#6-how-it-was-written)
7. [License](#7-license)

---

## 1. What is in it

| File | What it is | Format |
|---|---|---|
| `ucode/rm486ucode.hex` | the control store image, 2,560 words | text, one 40-bit word per line, 10 hex digits |
| `ucode/rm486ucode.mif` | the same image, as a Quartus memory initialization file | MIF, 4,096 words of 40 bits; the words above 2,559 are 0 |
| `ucode/rm486ucode_entry.hex` | the first-level entry table of the decoder | text, 1,024 lines of 64 bits |
| `ucode/rm486ucode_group_entry.hex` | the second-level (ModR/M group) entry table | text, 1,024 lines of 16 bits |
| `docs/INTERFACE.md` | what the files expect from the CPU | |
| `STATUS.md` | what is covered, and where it differs from the reference microcode | |

The four files in `ucode/` are the ones of the core (`rtl/cpu/z486/`).

---

## 2. What it needs

The z486 of rm-FMTownsIIMX_MiSTer (`rtl/cpu/z486/`), which has changes the
microcode relies on; every changed file says so in its first lines:

- a control store of 4,096 words (2,560 before the change), started from an
  initialization file;
- the two entry tables given as parameters (`ENTRY_HEX`, `GROUP_HEX`);
- three added codes: `SRC_DX16`, `SDEF` and `DNUL`;
- two corrections: what the jump `JNO` reads, and no word running in the cycle
  a data page fault is raised.

[docs/INTERFACE.md](docs/INTERFACE.md) describes each of them, the word format
and the tables.

---

## 3. How the core uses it

From `rtl/towns/TOWNSMiSTer.sv` of rm-FMTownsIIMX_MiSTer, whose wrapper
`z486_towns` hands the parameters down to z486:

```systemverilog
z486_towns #(
    .ENTRY_HEX    ("rm486ucode_entry.hex"),
    .GROUP_HEX    ("rm486ucode_group_entry.hex"),
    .UCODE_HEX    ("rm486ucode.hex"),
    .UCODE_MIF    ("rtl/cpu/z486/rm486ucode.mif"),  // init_file of the control store
    .UCODE_ONBOARD(1'b1)                            // run from the image in the bitstream
) cpu ( /* ... */ );
```

- The entry tables are read with `$readmemh`, through the `SEARCH_PATH` of
  `rtl/cpu/z486/z486.qip`.
- `UCODE_MIF` is the initialization file of the control store block RAM, named
  from the project folder. `UCODE_HEX` is the same image for the branch of
  `ucode_rom.sv` without that block RAM.

The core also accepts a control store image at run time, in the format of
`rm486ucode.hex`, from the SD card (`boot1.rom`): it writes the image into the
store while the CPU is held in reset (`rtl/cpu/ucode_hex_loader.sv`). With the
image in the bitstream that file is not needed.

---

## 4. Status

**Version 1.0** (October 2026).

It runs the FM Towns II MX core on MiSTer — the BIOS, Towns OS and games — since
17 October 2026. It covers what z486 executes: real mode, protected mode with
its privilege levels, virtual-8086 tasks, paging, task switches, the 486
additions the decoder knows, and the interface to z486's x87 unit. The core
builds z486 without the x87 unit: that interface was verified in simulation.

[STATUS.md](STATUS.md) lists the areas, the timing, and the cases where it
behaves differently from the reference microcode — on purpose but for one limit
of z486, and mostly where that microcode departs from Intel's definition of the
instruction.

---

## 5. Verification

- **Against the reference microcode, as a black box.** A second session ran z486
  with the reference microcode (the oracle) and answered, for every test
  program, with what the CPU did: registers, flags, memory, bus cycles and the
  clock count. The programs go from decoding and arithmetic to faults, task
  switches, virtual-8086 mode, paging and the x87 interface. What is known to
  differ is listed in STATUS.md: intentional, but for one limit of z486.
- **Timing.** In the timing benches no instruction form is slower than with the
  reference microcode: 1,608 forms in real mode, 222 forms of `OUT` after a
  memory write, and 63 blocks in protected mode at levels 0 and 3 and in a
  virtual-8086 task.
- **Against an independent x86 emulator**, as a third opinion where the reference
  microcode and Intel's definition disagree.
- **On the hardware**: the FM Towns II MX core on MiSTer, since 17 October 2026.

The test programs, the oracle and the tools are not in this repository (§6).

---

## 6. How it was written

Clean room, with two sessions that never shared any microcode.

- **The writing session** worked from the RTL of z486 without its microcode,
  Intel's public manuals of the 386, the 486 and the later processors, an
  independent x86 emulator, and the answers of the oracle: for each program it
  sent, what the CPU did and in how many clocks — never the content of a
  microcode word. It never opened the reference microcode, in any form.
- **The control session** knew the reference microcode, built the oracle (z486
  with that microcode compiled in, used as a black box), checked every release
  of the writing session and its provenance, and passed back behaviour only.

The work took six days, from 11 to 16 October 2026. The material of the
process — the oracle, the exchanges between the sessions, the tools and the
test programs — stays private.

**Provenance.** The image has 2,560 words, 1,042 of them distinct. Of the
2,560, 5 are equal to the word at the same address of the reference image, and
61 to some word anywhere in it (the reference image has 1,436 distinct words).
The five sit at entry points that the RTL of z486 runs with its own hard-wired
recipes (`ucode_recipes.svh`: 013h and 015h, memory stores; 086h, 09Dh and 09Fh,
stack operations), so it is the RTL that fixes what they do.

---

## 7. License

rm486ucode is Copyright (c) 2026 Umberto Parisi (rmonic79). It is released
under the **GNU General Public License, version 3 or (at your option) any later
version**: the full text is in [LICENSE](LICENSE).

For use without the obligations of the GPL — for example in a closed-source
product — a **commercial license** is available from the author, who can also
be contacted for other licensing needs: rmonic79 on GitHub.

z486 is not part of this repository and has its own license.

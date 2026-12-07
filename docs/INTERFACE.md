# Interface

What the files of rm486ucode expect from z486. They were written for the z486 of
rm-FMTownsIIMX_MiSTer (`rtl/cpu/z486/`), the Fujitsu FM Towns II MX core for
MiSTer, and verified on it. The end of this page lists the changes of that z486
that the microcode uses or is known to rely on. That tree has others, which adapt
z486 to the FM Towns or fix it; how the microcode behaves without them, or
anywhere else, is not known. File and signal names below are those of that tree.

## The control store

- 4,096 words of 40 bits, a simple dual-port block RAM (`ucode_rom.sv`), read
  by the microsequencer exactly as a ROM.
- The image is 2,560 words (`rm486ucode.hex`); `rm486ucode.mif` is the same
  image over the 4,096 words, the words above 2,559 at 0, to be the
  `init_file` of the block RAM.
- The word keeps the format of z486; its fields:

| Bits | Field | Meaning |
|---|---|---|
| 39:37 | kind | kind of the word, read early for the second decode stage (`q_kind_early`, `d2_kind`) |
| 36:31 | alusrc | second ALU operand |
| 30:24 | dest | destination |
| 23:18 | source | source |
| 17:11 | aluop | ALU operation |
| 10:8 | opcode | sequencer operation (next word, jump, return to the next instruction, repeat) |
| 7:6 | subcode | qualifier of the opcode and of the bus code |
| 5:0 | buscode | bus or segment operation |

The codes of each field are the localparams of `z486_pkg.sv`.

## The entry tables

The decoder finds the first microcode word of an instruction in two tables,
given to z486 by the parameters `ENTRY_HEX` and `GROUP_HEX` (`decoder.sv`).

**First level**, `rm486ucode_entry.hex`: 1,024 lines of 64 bits.

- Line: `{opcode[7:0], REP prefix, 0F prefix}`.
- Each line holds four 16-bit entries; the entry is chosen by
  `{32-bit operand size, protected mode}`: bits `[16*k +: 16]` with
  `k = {data32, pe}`.

**Second level**, `rm486ucode_group_entry.hex`: 1,024 lines of 16 bits, for
the instructions that the ModR/M byte selects inside a group.

- Line: `{group code[5:0], ModR/M reg[2:0], ModR/M mod != 11b}`, the group
  code being the one z486's decoder computes from the opcode, the operand size
  and the mode.

**An entry** (both tables):

| Bits | Meaning |
|---|---|
| 11:0 | address of the first word in the control store |
| 12 | stack direction (with bit 13) |
| 13 | stack operation |
| 15:14 | not used, 0 |

## The three codes added to z486

No word of the reference microcode (README) uses them.

| Code | Field | Value | What it does |
|---|---|---|---|
| `SRC_DX16` | source | 37h | DX zero-extended: the port of `IN`/`OUT DX` in one word |
| `SDEF` | buscode | 2Bh | loads the whole descriptor cache of a segment in one word: bytes 0-3 from alusrc, 4-7 from source |
| `DNUL` | buscode | 2Ah | makes null the ES, DS, FS or GS named by dest when the CPL is above its DPL and it is not conforming code |

## The changes to z486

Each changed file of rm-FMTownsIIMX_MiSTer says so in its first lines.

- **Writable control store** (`ucode_rom.sv`, `microsequencer.sv`, `z486.sv`):
  the ROM becomes a dual-port block RAM; port B reads exactly as the ROM
  (registered address, unregistered data), port A writes an image while the
  CPU is held in reset.
- **4,096 words** (`ucode_rom.sv`): all 12 address bits (2,560 words
  before the change).
- **Initialization file** (`ucode_rom.sv`, `microsequencer.sv`, `z486.sv`):
  parameters `UCODE_HEX` and `UCODE_MIF` passed down to the block RAM, so that
  the CPU starts with the image in the bitstream.
- **Entry tables as parameters** (`decoder.sv`, `z486.sv`): `ENTRY_HEX` and
  `GROUP_HEX` name the two files.
- **The three codes** (`z486_pkg.sv`, `data_unit.sv`, `z486.sv`,
  `segmentation_unit.sv`): `SRC_DX16`, `SDEF` (with the segment command
  `SEG_CMD_DESC`) and `DNUL`.
- **What `JNO` reads** (`z486.sv`): the overflow flag of the program
  (`eflags_fwd`) instead of the internal copy, which at the start of an
  instruction can still hold the result of the instruction before. `INTO`
  decides with `JNO` in its first word.
- **Data page fault** (`z486.sv`, `core_live`): no word runs in the cycle a
  data page fault is raised. `LODS`, `REP LODS`, `REP CMPS` and `LEAVE` write
  registers of the program in the word that waits for a read, which must not
  happen when the read faults.

# Status

**Version 1.0** (October 2026): the image of the Fujitsu FM Towns II MX core for
MiSTer, [rm-FMTownsIIMX_MiSTer](https://github.com/rmonic79/rm-FMTownsIIMX_MiSTer), in
use there since 17 October 2026. It was written for that core and verified on its
z486: how it behaves anywhere else is not known.

## What it covers

What z486 executes, checked against the reference microcode in these groups of test
programs:

- instruction decoding, prefixes and the entry tables;
- registers and memory, stack and jumps;
- shifts and bit instructions, multiply and divide;
- strings and ports;
- real mode, and the faults of real mode;
- system instructions;
- control transfers across privilege levels: calls, returns, gates, interrupt
  and fault delivery;
- task switches and virtual-8086 tasks;
- paging;
- the 486 additions the decoder knows;
- the interface to z486's x87 unit;
- restart after a fault in the middle of an instruction;
- timing.

## Timing

In the timing benches no instruction form is slower than with the reference
microcode: 1,608 forms in real mode, 222 forms of `OUT` after a memory write,
and 63 blocks of instructions in protected mode at levels 0 and 3 and in a
virtual-8086 task.

## Undefined flags

Where Intel leaves a flag undefined, it follows the reference microcode: `RCL`/`RCR`
on 8 or 16 bits with a count above the width (OF), `BSF`/`BSR` (CF, OF, SF,
PF, AF) and `AAD` (CF, OF, AF).

## Where it differs from the reference microcode

On purpose, except one. In most cases the reference microcode departs from Intel's
definition of the instruction and rm486ucode follows the definition; in the
others the reference microcode stops the machine, does something a 486 does not, or
leaves an instruction that cannot be resumed. The exception is the pointers of
`FNSTENV` and `FNSAVE`: a limit of z486, not a choice.

| Instruction | When | reference microcode | rm486ucode |
|---|---|---|---|
| `POPAD` | 16-bit stack, and the value in the place of ESP has a different high half | the high half of ESP takes it | the place of ESP is skipped: only SP changes |
| `IRETD` in real mode | AC (bit 18) set in the flags image | AC stays 0 | AC comes from the image, as defined |
| Fault delivery in real mode (divide error, invalid opcode) | 16-bit stack, high half of ESP not 0 | the high half of ESP goes to 0 | only SP changes (`INT n`, `INT3`, `INTO` and the single-step trap leave it in both) |
| `INVD`, `WBINVD` | always | invalid opcode (vector 6), as the 386 decoder | no visible effect, as defined; #GP outside level 0 |
| `LLDT` with a null selector | a local table was loaded | the old table stays usable (`LAR` on a local selector succeeds) | no local table: every local selector is outside it (`LAR` gives ZF=0) |
| Interrupt or trap gate whose selector has RPL > 0 | RPL above the DPL of the code segment | the handler is not entered, the machine stops | entered: the RPL of a gate's selector is not looked at |
| Fault during the delivery of a fault | the second fault comes from the checks of the delivery, both of the double-fault kind | the machine stops | double fault, vector 8, error code 0 |
| 16-bit `IRET` to an outer level with a 32-bit stack | always | the high half of ESP takes the next stack word | the high half of ESP goes to 0 |
| `IRET` or far `RET` to an outer level | the fault is found after the code segment check (stack selector null, RPL or DPL not the new level, not writable data, not present) | the fault is not delivered, the machine stalls | #GP (#SS if not present) with the selector; the level does not change |
| Far `CALL` through a call gate | the call faults (gate not present, bad selector, privilege) | error code with EXT = 1 | EXT = 0: the fault comes from the program |
| 4-byte `IN`, `OUT`, `INS`, `OUTS` above IOPL or in a V86 task | the permission bit of the third or fourth byte is set | allowed: only the first two bytes are checked | #GP: every byte of the access is checked |
| `REPNE` (`F2`) with `MOVS`, `STOS`, `LODS`, a form the manuals do not define | an element faults in the middle | CX keeps its starting value while SI and DI have advanced: the instruction cannot be resumed | CX is updated at every element, as with `REP` (`F3`) |
| Task switch | the new TSS has a selector that cannot be loaded | the machine stops, no fault | the fault is delivered in the new task, at its first instruction (vector 10, 11 or 12, selector in the error code) |
| `FRSTOR`, `FNSAVE` | with the x87 unit | `FRSTOR` never ends (16-bit words, the unit expects 32-bit ones) | works: the registers travel as 20 dwords (so without the unit the cycles on port FCh are 20 of 32 bits, not 40 of 16) |
| `FNSTENV`, `FNSAVE`: last instruction and operand pointers | always | wrong values: the instruction offset always 0, the operand offset plus 16 times the opcode | what the x87 unit gives, zero; without the unit the reads of the port, all ones. Not a choice: the register of the instruction offset cannot be read back in z486 |
| `FLD m32` and 32-bit memory arithmetic (`D8` with memory, `D9 /0`) | with the x87 unit, TS set by the previous instruction | executed | vector 7, as the other coprocessor instructions |
| Coprocessor instructions the x87 unit does not have (`FBLD`, `FST ST(i)`, `FXTRACT`, `FPREM1`, `FYL2XP1`, `FSINCOS`, forms that are not 387 instructions) | always | do nothing; `FBLD` and `DB /6` never end with the unit | invalid opcode (vector 6), after the EM and TS checks: no coprocessor instruction can stop the machine |
| Pending unmasked coprocessor exception, instructions with a memory operand | with the x87 unit | not looked at | vector 16 before the instruction, as a 387 does (not for `FNSTCW`, `FNSTSW`, `FNSTENV`, `FNSAVE`) |
| `0F 07` (`LOADALL` of the 386) | always | executed | invalid opcode (vector 6), as on a 486 |
| A stack instruction right after a 16-bit write of SP by the microcode | high half of ESP not 0, only with z486's hard-wired paths turned off (a simulation-only mode) | the high half of ESP goes to 0 | the high half stays, as defined |
| Far `RET` and `IRET` to an outer level: the data segment registers the return makes null | the register holds data with DPL below the new level, or non-conforming code | the selector goes to 0 but the cache keeps the old descriptor: level 3 still reads and writes the segment of level 0 | the cache becomes that of a null selector: a write gives #GP(0); a read does not fault, as for every null segment of z486 |

The first three show only in real mode with the high half of ESP or EBP not
0, or with an `IRETD` that sets AC, a flag without effect in real mode.

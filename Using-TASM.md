The Telemark Assembler (TASM) is a table driven cross assembler for the MS-DOS and LINUX environments. Assembly source code, written in the appropriate dialect (generally very close to the manufacturers assembly language), can be assembled with TASM, and the resulting object code transferred to the target microprocessor system via PROM or other mechanisms. It supports both Z80 and Z180 op codes.

The [TASM User Manual](https://github.com/feilipu/NASCOM_BASIC_4.7/blob/master/TASM31/The%20Telemark%20Assembler%20Manual.pdf) describes how to use it.

TASM v3.2 is used by RomWBW on 32 bit Windows. [TASM v3.1](https://github.com/feilipu/NASCOM_BASIC_4.7/tree/master/TASM31) can be used in a 16 bit DOSBOX on Linux environments. There is no relevant functional difference between these two build versions.

For new RC2014 C and mixed C/asm projects, prefer **[Z88DK](Using-Z88DK)** (`z88dk-z80asm` / `zcc`) as the primary toolchain. TASM remains useful for legacy sources and RomWBW’s Windows build scripts.

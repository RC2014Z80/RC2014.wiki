[__Z88DK__](https://github.com/z88dk/z88dk) is a complete development toolkit for the 8080, gbz80, z80, z180, z80n and Rabbit processors.

The [Z88DK wiki](https://github.com/z88dk/z88dk/wiki) is the source for information relating to how to install and use the Z88DK generally. This wiki entry is specific to the RC2014.

The Z88DK contains two C compilers, an assembler / linker / librarian, data compression tools and a utility for processing the raw binaries into forms needed by specific targets (appmake).

It comes with an extensive library of functions written in assembly language that implements the C standard and many extensions supporting specific target hardware. It holds the largest repository of z80 code on the Internet.

Development in assembly language or C is completely integrated; projects can be 100% assembler, 100% C or any mixture of the two. The toolset treats both as first-class languages and is designed to make it very easy to mix them at will with C and asm functions being able to call each other or make use of the hand-optimized library functions.

## Installation

The [Z88DK Installation page](https://github.com/z88dk/z88dk/wiki/installation) has full instructions on how to install the compilers and environment.

Development pace within Z88DK is fairly rapid, and as such it is best to use a [git clone of the z88DK repository](https://github.com/z88dk/z88dk) and build your own installation where possible.

Where you prefer (for MacOS or Windows platforms), the [latest nightly](http://nightly.z88dk.org/) should be installed.

To clone the current Z88DK Github package:
```
git clone https://github.com/z88dk/z88dk.git
sudo apt-get install expect texinfo libxml2-dev flex bison gputils libboost-dev
```
This will create a populated z88dk directory in the current working directory.

To succeed in building the `z80svg` graphics tool you need the `libxml2` library to be previously installed, although its absence will not prevent the rest of the kit from building.

Then to build  the z88dk, just type:
```
cd z88dk
git submodule update --init --recursive
chmod 777 build.sh
./build.sh
```
You can run z88dk keeping it in the current location, all you need to do is to set the following environment variables.

Supposing you have bash (most likely it is your system default shell) and you want to keep z88dk in your home directory, you can configure it permanently in this way:

```
vi ~/.profile
```
Modify the configuration by adding these lines (with the appropriate paths).

```
export PATH=${PATH}:${HOME}/z88dk/bin
export ZCCCFG=${HOME}/z88dk/lib/config
```

A system install is not supported in this release of Z88DK.

Then to install the `sdcc` compiled specifically for the Z88DK, also called `zsdcc`, these are the instructions.

Check out the current development version of `sdcc`. If you already have the `sdcc/sdcc-code` tree available from a previous checkout you can instead perform an update.

```
svn checkout svn://svn.code.sf.net/p/sdcc/code/trunk@11311 sdcc-code
# or if you're doing this to refresh your sdcc installation...
cd sdcc-code
svn update
```

You will have to apply the patch found in [`src/zsdcc`](https://github.com/z88dk/z88dk/tree/master/src/zsdcc) and build sdcc from source. Copy [`sdcc-z88dk.patch`](https://github.com/z88dk/z88dk/blob/master/src/zsdcc/sdcc-z88dk.patch) into the `sdcc-code` directory.

The supplied configuration options disables all ports other than the Z80 family ports, and turns off compilation of many libraries. This will prevent errors from completing the build process, and results in a smaller binary.

```
cd sdcc-code/sdcc
patch -p0 < ../sdcc-z88dk.patch
cd sdcc
./configure --disable-mcs51-port --disable-avr-port --disable-ds390-port --disable-ds400-port --disable-hc08-port --disable-pic-port --disable-pic14-port --disable-pic16-port --disable-stm8-port --disable-tlcs90-port --disable-s08-port --disable-pdk14-port --disable-pdk15-port --disable-pdk16-port --disable-ucsim --disable-device-lib --disable-packihx
make
```

Copy the patched `sdcc` executable to {z88dk}/bin and rename it `zsdcc`.
Copy the `sdcpp` preprocessor executable to {z88dk}/bin and rename it `zsdcpp`.

```
cd bin
cp sdcc {z88dk}/bin/zsdcc
cp sdcpp {z88dk}/bin/zsdcpp
```
Undo the patch.

```
cd ..
patch -Rp0 < ../sdcc-z88dk.patch
```

You can stop here and verify the install was successful below. Keeping the sdcc source tree in an unpatched state can allow you to update the zsdcc binary by repeating the steps above as sdcc itself is updated. Both z88dk and sdcc are active projects that see frequent updates.

To verify that sdcc is usable from z88dk, try compiling [`sudoku.c`](http://z88dk.cvs.sourceforge.net/viewvc/z88dk/z88dk/libsrc/_DEVELOPMENT/EXAMPLES/sudoku.c) for the rc2014 target using sdcc:

```
zcc +rc2014 -subtype=sio -v -m -SO3 --max-allocs-per-node200000 --c-code-in-asm --list sudoku.c -o sudoku -create-app
```

### Using the C compilers

Assuming we have a source code called `test.c`.

```C
int main(void)
{
     return(0);
}
```
We can compile it and produce binary CODE and DATA sections. The CODE and DATA sections need to be concatenated, and then assembled into an Intel HEX file by appmake.

```
zcc +rc2014 -subtype=none -v -m -SO3 --max-allocs-per-node200000 --c-code-in-asm --list test.c -o test -create-app
```

The binary code can be checked by installing and then using a disassembler z80dasm

```
sudo apt install z80dasm
z80dasm --address --labels --origin=0x9000 test.bin
```

## Compiler

There are two C compilers available. One C compiler is `sccz80` which is derived from small-C but z88dk's version has seen continuous development over the past 30 years so it's had most of the limitations of small-C removed. For example, floating point is supported, ANSI C declarations are supported, 8/16/32-bit integers are supported and so on.

The other C compiler is a patch of `sdcc`, another open source compiler that attempts to implement subsets of C89, C99 and C11. `sdcc` is an optimizing compiler and z88dk's patch improves on sdcc's output by supplying a few Z80 bugfixes not yet incorporated into sdcc itself, providing a large number of optimised intrinisc compiler functions, and by supplying a very large set of peephole rules to further improve output.

You can choose which C compiler you use by selecting the appropriate switch on the command line. In your makefile you are using `sccz80` if you use `-clib=new`. To use `zsdcc`, `-clib=sdcc_ix` or `-clib=sdcc_iy` would appear in the compile line.

## Basic Usage
A command line for compiling a C file or `.lst` file containing a simple list of mixed C and asm files can look complicated, but really it is pretty straight forward. 

```
zcc +rc2014 -subtype=hbios -clib=sdcc_iy -SO3 -v -m --list --c-code-in-asm --max-allocs-per-node100000 --math32 -llib/hbios/time -llib/hbios/diskio_hbios -llib/hbios/ff @mytest.lst -o mytest -create-app
```
- `zcc` is the preprocessor, and is always used. Calls to the individual compilers, assembler, linker, and packager are not typical.
- `+rc2014` is the target. Unless you're prefering the CP/M `+cpm` or HBIOS `+hbios` targets, you should always use this `+rc2014` target.
- `-subtype=hbios` is the subtype, as described below. If it is missing, a default subtype will be selected.
- `-clib=sdcc_iy` is the compiler and library choice. If you prefer to use `sccz80` then use `-clib=new`.
- `-SO3` is the optimisation. Unless you're debugging the compiler, always use this maximum optimisation setting.
- `-v` is verbose. `-vn` is silent compilation.
- `-m` produces a map file. This is very useful to see where each label and section is located in memory.
- `--list` produces an assembly listing of the C files and the crt.
- `--c-code-in-asm` includes C comments in the assembly listing. This is useful to track specifically what assembly is being generated from your C. Often simple adjustments to your C can substantially improve the generated assembly. Don't use this for your final build, as some optimisations may be affected by comments interspersed within the assembly files.
- `--max-allocs-per-node100000` defines how aggressively the `zsdcc` compiler should attempt to optimise the code. Typical values range from 3000 to 400000. Increasing the value produces better code, but the compilation time can become excessive.
- `--math32` use the new `math32` library. The traditional `math48` library is linked by `-lm`.
- `-llib/target/library` links a specific 3rd party library.
- `@mytest.lst` is a file containing a simple list of C and assembly programs to be compiled and linked into one outcome. If you have only one C file `myfile.c` is then the form used instead.
- `-o test` specifies the root of the output files. `test_CODE`, `test_DATA`, and `test_UNASSIGNED` should be generated. `test_UNASSIGNED` should have 0 bytes content; there should be nothing unassigned.
- `-create-app` calls upon `appmake` to produce the final binary and Intel HEX files required to upload to the RC2014.

## Libraries

The [classic C library](https://github.com/z88dk/z88dk/wiki/Classic-Overview) is the C library that has always shipped with z88dk. It has many `crts` available for it that allows compiling for a lot of target machines out of the box. The level of library support varies by target with the best supported having sprite libraries, sound, graphics, etc supplementing the standard C library. It is mostly written in machine code and has a small stdio implementation. However, at this time it cannot be used to generate ROMable code as it mixes variables with code in the output binary.

The [new C library](https://www.z88dk.org/wiki/doku.php?id=temp:front#c_library_reference_new) is a rewrite from scratch with the intention of meeting a subset of C11 compliance. It is 100% machine code, is written to be compatible with any C compiler, and can generate ROMable code with separation of ROM and RAM data. The stdio model is object oriented and allows device drivers to be written using code inheritance from the library. Although it's not finished (it's missing disk io and non-blocking io), it is in an advanced state.

The choice of C library is made on the compile line. `-clib=new`, `-clib=sdcc_ix` and `-clib=sdcc_iy` all use the new C library. Anything else uses the classic C library. In order to generate ROMable code, you should really be using the new C library.

The `sdcc_ix` and `sdcc_iy` libraries are chosen when `zsdcc` is the compiler and are selected between by either `-clib=sdcc_ix` or `-clib=sdcc_iy` on the compile line. The difference between the two is which index register the C library uses. `sdcc_ix` corresponds to the library using `ix` and `sdcc_iy` corresponds to the library using `iy`, leaving `ix` to the compiler to use for the stack frame pointer.

It's always preferable to use the `sdcc_iy` version of the library because this gives zsdcc sole use of `ix` for its frame pointer while the library uses iy. If `sdcc_ix` is selected, zsdcc and the library must share `ix` which means the library must insert extra code to preserve the `ix` register when it is used. This means the `sdcc_iy` compile will be smaller and faster.

z88dk's C libraries are different from other development environments and compilers in that they are written in z80 (8080, z180, z80n) assembly language, so they are more compact and faster than other C libraries which are written in C.

z88dk new library offers two floating point libraries. The [`math48` library](https://github.com/z88dk/z88dk/blob/master/libsrc/_DEVELOPMENT/math/float/math48/MATH48_MANUAL.txt) is the default ( `-lm`), and has been proven correct over many years. The new [`math32` library](https://github.com/z88dk/z88dk/blob/master/libsrc/_DEVELOPMENT/math/float/math32/readme.md) is written to take advantage of z180 and z80n (SpectrumNext) hardware multiply instructions (`--math32` and `--math32_fast`), and is mostly IEEE754 32-bit floating point compliant. The `zsdcc` compiler also works with 32-bit floating point numbers, and therefore the additional accuracy provided by `math48`, with a 40-bit matissa, is mostly unused.

## 3rd Party Libraries

External libraries are installed using the `z88dk-lib` tool. The `z88dk-lib` function is used to install a library for the desired target. e.g. for the ff library on the rc2014 machine.

```bash
z88dk-lib +rc2014 ff
```
Some further examples of `z88dk-lib` usage.

* libraries list help
```
z88dk-lib
```
* list 3rd party libraries already installed for the rc2014 target
```
z88dk-lib +rc2014
```
* remove the `libname1` `libname2` ... libraries from the rc2014 target, `-f` for no nagging about deleting files.
```
z88dk-lib +rc2014 -r -f libname1 libname2 ...
```
### Library Usage
Once installed, the libraries can be linked against on the compile line by adding `-llib/target/library` and the include file can be found with `#include <lib/target/library.h>`.

A collection of [libraries relevant to the RC2014](https://github.com/feilipu/z88dk-libraries) can be found here. Specifically the `ff`, `diskio_hbios`, and `time` libraries are worth attention.

## RC2014 Target

The support for the RC2014 within Z88DK is extensive. To differentiate build characteristics across different hardware and software environments Z88DK uses the concept of subtypes. Depending on your interest and hardware different subtypes can be invoked.

Whilst the default configurations of each subtype are provided [here](https://github.com/z88dk/z88dk/blob/master/libsrc/_DEVELOPMENT/target/rc2014/crt_config.inc), it is easy to use `#pragma` defines from within your program or from the command line to change any configuration as needed.

The ACIA and SIO subtypes are useful to build ROM-able code, that includes configuration and driver code for either the ACIA or SIO/2 serial hardware. There is no dependency on a monitor or other code pre-existing on your RC2014. Both require the RC2014 Classic, Mini, Micro, as a minimum starting point, but can be configured to support all the RAM or ROM available on a RC2014 Plus or Pro as requrired.

The BASIC subtype is useful if you have a RC2014 Classic, Mini, or Micro with a BASIC ROM. As this is the minimum starting point for the RC2014 world, it is expected that quite a few people will be able to use this option, together with the [hexload](https://github.com/RC2014Z80/RC2014/tree/master/BASIC-Programs/hexload) program, to get started in writing their own C or assembly programs.

The CPM subtype is a useful adjunct to the [Z88DK classic CPM target](https://github.com/z88dk/z88dk/wiki/Platform---CPM). It can be used to get direct access to hardware, drivers, and libraries available for the RC2014, that don't exist in the classic target. For example, the IDE drivers and FAT32 support available to the RC2014 new library are not found in the classic library CPM target.

The HBIOS subtype is similarly an adjunct to the [Z88DK HBIOS target](https://github.com/z88dk/z88dk/tree/master/libsrc/_DEVELOPMENT/target/hbios), and can be used to provide access to RC2014 specific hardware. However as HBIOS supports most hardware available to the RC2014 there is little to distinguish these two alternatives.

### ACIA

The `zcc +rc2014 -subtype=acia` subtype is designed for the RC2014 Classic, Mini, or Micro platforms where RAM is located from `0x8000` and ROM is located at `0x0000`, and the [MC68B50 (ACIA)](https://rc2014.co.uk/modules/serial-io/) module is installed.

The Z88DK default configuration table is located [here](https://github.com/z88dk/z88dk/blob/master/libsrc/_DEVELOPMENT/target/rc2014/crt_config.inc#L19).

### SIO

The `zcc +rc2014 -subtype=sio` subtype is designed for the RC2014 Classic, Mini, or Micro platforms where RAM is located from `0x8000` and ROM is located at `0x0000`, and the [SIO/2](https://rc2014.co.uk/modules/dual-serial-module-sio2/) module is installed.

The Z88DK default configuration table is located [here](https://github.com/z88dk/z88dk/blob/master/libsrc/_DEVELOPMENT/target/rc2014/crt_config.inc#L68).

### BASIC

The `zcc +rc2014 -subtype=basic` subtype is designed for the RC2014 Classic, Mini, or Micro platforms and the BASIC ROM is installed.

By default programs are loaded at `0x9000` to allow space between `0x8000` where RAM originates and the code origin for BASIC and to initially load a [hexload](https://github.com/RC2014Z80/RC2014/tree/master/BASIC-Programs/hexload) program to support uploading the code. To provide the maximum space for code, data, bss, and heap space, code is loaded at `0x9000`, data, bss, and heap follow contiguously using RAM through to `0xFFFF`. The stack is configured to start at `0x9000` and grow downwards. It is possible that the stack may overwrite the hexload program requiring it to be reloaded before a new version of your program can be loaded, but this is unlikely.

The Z88DK default configuration table is located [here](https://github.com/z88dk/z88dk/blob/master/libsrc/_DEVELOPMENT/target/rc2014/crt_config.inc#L169).

For example for [`sudoku.c`](https://github.com/z88dk/z88dk/blob/master/libsrc/_DEVELOPMENT/EXAMPLES/sudoku.c) :
```
zcc +rc2014 -subtype=basic -SO3 --max-allocs-per-node200000 sudoku.c -o sudoku -create-app
```
Or for [`umchess.c`](https://github.com/z88dk/z88dk/blob/master/libsrc/_DEVELOPMENT/EXAMPLES/umchess.c) :
```
zcc +rc2014 -subtype=basic -SO3 --max-allocs-per-node200000 umchess.c -o umchess -lm --fsigned-char -create-app
```
This will create an IHEX file with the origin at `0x9000`, which can be loaded into the RAM of the RC2014 using the ['hexload'](https://github.com/RC2014Z80/RC2014/tree/master/BASIC-Programs/hexload) BASIC program with the standard RC2014 BASIC ROM.

The memory model for this implementation has the C data and bss sections will follow immediately after the C code loaded at `0x9000`, and the C stack will be located at `0x9000` and grow down.

To ensure there is no conflict with BASIC, the initial `Memory top?` question should be answered with `35071` (`0x88FF`) or lower.

Further information on preparing C programs can be found on the [hexload page](https://github.com/RC2014Z80/RC2014/tree/master/BASIC-Programs/hexload#how-to-prepare-c-programs).

### CPM

The `zcc +rc2014 -subtype=cpm` subtype is designed for any RC2014 running CP/M.

As is traditional, programs are loaded at `0x0100` and rely on BDOS calls for all access to hardware. This subtype doesn't have direct access to a file system as the new library doesn't currently support file I/O. To use file I/O in a CP/M application it is necessary to either: use the +cpm target and classic library, or use the [ChaN FatFS library](https://github.com/feilipu/z88dk-libraries/tree/master/ff) and the [RC2014 IDE module](https://www.tindie.com/products/Semachthemonkey/8255-based-ide-disk-drive-interface-for-rc2014/) for direct access to FAT32 formatted CF or IDE drives.

The Z88DK default configuration table is located [here](https://github.com/z88dk/z88dk/blob/master/libsrc/_DEVELOPMENT/target/rc2014/crt_config.inc#L218).

To use this subtype for RC2014, this is the relevant command line for the program `Test.c`.
```
zcc +rc2014 -subtype=cpm -clib=sdcc_iy -SO3 -v -m --list --max-allocs-per-node100000 --math32 -llib/rc2014/ff Test.c -o Test -create-app
```
The `ff` library must be installed for the RC2014 target, and then used as shown.

### HBIOS

The `zcc +rc2014 -subtype=cpm` subtype is designed for any RC2014 running RomWBW.

As is traditional, programs are loaded at `0x0100` and rely on HBIOS calls for all access to hardware. The HBIOS API is defined in the [RomWBW Architecture](https://github.com/wwarthen/RomWBW/blob/master/Doc/RomWBW%20Architecture.pdf) Document.

The Z88DK default configuration table is located [here](https://github.com/z88dk/z88dk/blob/master/libsrc/_DEVELOPMENT/target/rc2014/crt_config.inc#L117).

To use this subtype for RC2014, this is the relevant command line for the program `Test.c`.
```
zcc +rc2014 -subtype=hbios -clib=sdcc_iy -SO3 -v -m --list --max-allocs-per-node100000 -llib/hbios/time -llib/hbios/diskio_hbios -llib/hbios/ff Test.c -o Test -create-app
```
The `time`, `diskio_hbios`, and `ff` libraries must be installed for the HBIOS target, and then used as shown.

## Application Examples

Many example programs are located in the [`EXAMPLES`](https://github.com/z88dk/z88dk/tree/master/libsrc/_DEVELOPMENT/EXAMPLES) directory of Z88DK, and further are located [here](https://github.com/z88dk/z88dk/tree/master/examples) and further external [examples here](https://github.com/z88dk/z88dk-ext).

This is one example which demonstrates a file copy, which will work under either ACIA or SIO subtypes with the IDE module or HBIOS subtype for any disk interface.

```
zcc +rc2014 -subtype=cpm -clib=sdcc_iy -SO3 -v -m --list --max-allocs-per-node100000 -llib/rc2014/ff fileCopyTest.c -o fileCopyTest -create-app
```
```
zcc +rc2014 -subtype=hbios -clib=sdcc_iy -SO3 -v -m --list --max-allocs-per-node100000 -llib/hbios/time -llib/hbios/diskio_hbios -llib/hbios/ff fileCopyTest.c -o fileCopyTest -create-app
```

```c
#include <stdlib.h>
#include <stdio.h>
#include <string.h>

#include <time.h>
#include <sys/time.h>

#if __RC2014
#include <lib/rc2014/time.h>        /* Declaration of system time */
#warning No timer calculation possible.
#else
#error Do you have time?
#endif

//#if __RC2014                      /* CPM subtype */
//#include <lib/rc2014/ff.h>        /* Declarations of FatFs API */
//#include <arch/rc2014/diskio.h>   /* Declarations of diskio & IDE functions */

#if __RC2014                        /* HBIOS subtype */
#include <lib/hbios/ff.h>           /* Declarations of FatFs API */
#include <lib/hbios/diskio_hbios.h> /* Declarations of diskio functions */
#include <arch/hbios.h>             /* Declarations of HBIOS functions */
#else
#warning - no FatFs library available
#endif

#pragma output CRT_ORG_BSS = 0x9000     // move bss origin to address 0x9000 (check map to confirm there is no overlap between data and bss sections)
#pragma printf = "%s %c %u %li %lu"     // enables %s, %c, %u, %li, %lu only

static FIL FileIn, FileOut;         /* File object needed for each open file */

#define BUFFER_SIZE 4096            /* size of working buffer (on heap) */

static BYTE * buffer;               /* working buffer */
                                    /* must be in bss (which is above 0x8000) for romwbw hbios buffer */

static FATFS * FatFs;               /* FatFs work area needed for each volume */
                                    /* Pointer to the filesystem object (on heap) */

int main (void)
{
    UINT bw;
    UINT br;
    DWORD bwt = 0;

    FRESULT res;

    struct timespec startTime, endTime, resTime;

    buffer = (BYTE *)malloc(sizeof(BYTE)*BUFFER_SIZE);          /* Get working buffer space */
    FatFs = (FATFS *)malloc(sizeof(FATFS));                     /* Get work area for the volume */

    startTime.tv_sec = 1577836800 - UNIX_OFFSET;

    clock_settime(CLOCK_REALTIME, &startTime);                  /* Set the time of day, y2k epoch */

    if ((res = f_mount(FatFs, "0:", 1)) == FR_OK) {             /* Give a work area to the default drive */
    
        printf("\r\n\nFatFs->fs_type %u\nFatFs->fsize %lu\n", FatFs->fs_type, FatFs->fsize);

        printf("\r\nOpening 0:random1.txt");

        if ((res = f_open(&FileIn, "0:random1.txt", FA_READ)) == FR_OK) {

            printf(" - Opened");

            if ((res = f_lseek(&FileIn, 0)) == FR_OK) {

                printf("\r\nCreating 0:random2.txt");

                if ((res = f_open(&FileOut, "0:random2.txt", FA_CREATE_ALWAYS | FA_WRITE)) == FR_OK) {

                    printf(" - Created\r\n\nCopying...");

                    clock_gettime(CLOCK_REALTIME,&startTime);

                    for (;;) {
                        res = f_read(&FileIn, buffer, sizeof(BYTE)*BUFFER_SIZE, &br); // put_rc(res);
                        if (res != FR_OK || br == 0) break;     // eof or error 
                        res = f_write(&FileOut, buffer, br, &bw); // put_rc(res);
                        bwt += bw;
                        if (res != FR_OK || bw != br) break;     // error or disk full
                    }

                    clock_gettime(CLOCK_REALTIME,&endTime);

                    f_close(&FileOut);

                    if ((res = f_unlink("0:random2.txt")) != FR_OK) {
                        printf("\r\nCouldn't delete 0:random2.txt - f_unlink error #%u\r\n", res);
                    }

                } else {
                    printf("\r\nCouldn't open 0:random2.txt - f_open error #%u\r\n", res);                
                }
             } else {
                printf("\r\nCouldn't seek 0:random1.txt - f_lseek error #%u\r\n", res);
            }
            f_close(&FileIn);
        } else {
            printf("\r\nCouldn't open 0:random1.txt - f_open error #%u\r\n", res);
        }

        timersub(&endTime, &startTime, &resTime);

        printf("\r\nCopied %lu bytes", bwt );
        printf(", the time taken was %li.%.4lu seconds\n", resTime.tv_sec, resTime.tv_nsec/100000 );

        f_mount(0, "0:", 0);                                    /* Free work area */
    } else {
        printf("\r\nCouldn't mount drive - f_mount error #%u\r\n", res);
    }
    // Perform any shutdown/cleanup.
    free(FatFs);
    free(buffer);
    return 0;
}
```
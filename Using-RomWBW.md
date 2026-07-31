RomWBW is available for any RC2014 model which has the [512k ROM 512k RAM module](https://www.tindie.com/products/semachthemonkey/512k-rom-512k-ram-romwbw-module-for-rc2014/) upgrade.  It can use the Compact Flash Module for storage, and also supports IDE drives, floppy drives and RTC.  RomWBW was written by Wayne Warthen and used on the RC2014 with his kind permission.

RomWBW is a ROM-based implementation of CP/M-80 2.2 and Z-System for all RetroBrew Computers Z80/Z180 hardware platforms including SBC 1/2, Zeta 1/2, N8, Mark IV, SC126/SC130 and RC2014. Virtually all RetroBrew hardware is supported including floppy, hard disk (IDE, CF Card, SD Card), Video, and keyboard. VT-100 terminal emulation is built-in.

The RomWBW ROM loads and runs the built-in operating systems directly from the ROM and includes a selection of standard/useful applications accessed via a ROM disk drive. A RAM disk drive is also provided to allow temporary file storage.

Pre-built [ROM images](https://github.com/wwarthen/RomWBW/tree/master/Binary) are included for all platforms. Detailed system customization is achieved by making simple modifications to a configuration file and running a build script to generate a custom ROM image. All source and build tools are included in the distribution. As distributed, the build scripts run under any modern 32 or 64 bit version of Microsoft Windows.

For full details, see RomWBW [Documentation](https://github.com/wwarthen/RomWBW/tree/master/Doc) ([System Guide](https://github.com/wwarthen/RomWBW/blob/master/Doc/RomWBW%20System%20Guide.pdf), [Hardware](https://github.com/wwarthen/RomWBW/blob/master/Doc/RomWBW%20Hardware.pdf), [Introduction](https://github.com/wwarthen/RomWBW/blob/master/Doc/RomWBW%20Introduction.pdf)) and [Releases](https://github.com/wwarthen/RomWBW/releases).

## Z88DK and RomWBW

RomWBW is supported by [Z88DK](https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK) in two different ways. Do **not** mix them up:

| Goal | z88dk target | Notes |
|------|--------------|--------|
| CP/M application under RomWBW (BDOS files, `.COM`-style load) | **`zcc +rc2014 -subtype=cpm`** (newlib RC2014 CPM CRT) **or** classic **`zcc +cpm`** | See [Using-Z88DK § CPM subtype](https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK#cpm-subtype) and [z88dk Platform — CPM](https://github.com/z88dk/z88dk/wiki/Platform---CPM) |
| Direct **HBIOS** API (no CP/M BDOS in the middle) | **`zcc +hbios`** — a **separate target**, not a `+rc2014` subtype | Faster console/device path for HBIOS; FatFs via `z88dk-lib +hbios …`. See [Using-Z88DK § HBIOS](https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK#hbios-target-romwbw) and [z88dk Platform — HBIOS](https://github.com/z88dk/z88dk/wiki/Platform---HBIOS) |

There is **no** `-subtype=hbios` on `+rc2014`. Prefer **`+hbios`** when you want HBIOS and optional FAT32 (`f_*`) access that shares media more easily with a modern PC. Prefer **`+rc2014 -subtype=cpm`** or **`+cpm`** when you want a normal CP/M application ABI.

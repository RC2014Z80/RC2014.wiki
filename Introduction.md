# Introduction

This page gives short context for the RC2014. Full narrative and diagrams stay on [rc2014.co.uk](https://rc2014.co.uk/).

## What the RC2014 is

The RC2014 is a modular **Z80** retro computer for home assembly. It is inspired by late-1970s and early-1980s machines (for example ZX81, UK101, S100, Superboard II, Apple I style ideas). It is **not** a clone of one specific product.

A typical base system uses:

* Through-hole parts on a **backplane**
* Separate **modules** (clock, CPU, ROM, RAM, serial I/O, and expansions)
* **5 V** TTL logic and **0.1″** headers on a shared bus
* Serial console at high baud rates (often **115200**, 8N2 on many BASIC setups)

You can start with Microsoft **BASIC** from ROM, run **CP/M** or **RomWBW**, use a machine-code **monitor** (SCM), or load programs built with assemblers and **Z88DK**.

## History (summary)

Spencer Owen designed the RC2014 after building Grant Searle–style Z80 systems on breadboard and Veroboard. The project grew through **Retro Challenge 2014** (the name **RC2014** comes from that contest). Custom PCBs replaced fragile wiring. Interest led to kits, a website, and a wide module ecosystem.

Source: [The RC2014 and its history](https://rc2014.co.uk/history/).

## Block diagram (summary)

Function is split across modules. Most modules share address, data, and control lines (for example **MREQ**, **RD**, **IORQ**) on the **backplane**.

A minimal set is:

| Module | Role |
|--------|------|
| Clock (and reset) | System timing |
| CPU | Z80 (and related options such as 8085 on some builds) |
| ROM | Firmware images (BASIC, monitors, CP/M loaders, …) |
| RAM | Program and data memory |
| Serial I/O | Console link to a terminal |

Slot order on the backplane is mostly free. Short bus runs help; the CPU is often placed near the centre. Other modules (storage, video, sound, I/O) use the same bus layout.

Source: [Block diagram](https://rc2014.co.uk/blockdiagram/).

## Operation and memory map

Exact maps depend on **ROM image**, **RAM size**, and **jumpers**. Common patterns:

* **BASIC** systems often place firmware at **0x0000** and use RAM from **0x8000** upward on 32k machines.
* User programs loaded from BASIC hex upload often start near **0x8400**–**0x9000** (see [Using Basic](Using-Basic) and [Using Z88DK](Using-Z88DK)).
* **Pageable ROM** and **64k RAM** systems support CP/M-style monitors and banked firmware.
* **RomWBW** uses large ROM/RAM modules and its own boot and bank model (see [Using RomWBW](Using-RomWBW)).

Always read the page for your ROM label, jumper sheet, and module docs before you assume a fixed map.

## Factory ROMs

Official factory images live in the GitHub tree:

* [ROMs/Factory](https://github.com/RC2014Z80/RC2014/tree/master/ROMs/Factory)

ROMs ship with **labels** that encode which image sits in each 8k bank. See [Decoding ROM labels](https://rc2014.co.uk/1515/decoding-rom-labels/) and the [Operation](Operation) page. For burning your own parts, see [Appendix](Appendix).

## Related

* [Electronics](Electronics) — kits and modules  
* [Assembly instructions](Assembly-Instructions)  
* [Operation](Operation)  
* [Home](Home)

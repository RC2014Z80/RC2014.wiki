# Appendix

Extra topics that support build, repair, and expansion. Official how-tos stay on [rc2014.co.uk](https://rc2014.co.uk/) and in the [RC2014 GitHub tree](https://github.com/RC2014Z80/RC2014).

## Burning ROMs

Factory images and label rules:

* [ROMs/Factory](https://github.com/RC2014Z80/RC2014/tree/master/ROMs/Factory)  
* [Decoding ROM labels](https://rc2014.co.uk/1515/decoding-rom-labels/)  

You need a programmer that supports your part (EPROM or flash, for example **27C512** or **39SF010** class devices used on some kits). Match the **file** to the **board jumpers** and **serial type**. After programming, verify the chip and label it.

RomWriter modules and similar tools appear in the [modules list](https://rc2014.co.uk/modules/) and in the [z80kits](https://z80kits.com/) tools category when in stock.

## Building your own modules

RC2014 is designed so that third-party and home modules are practical:

* Shared **bus** on 0.1″ headers  
* Standard and enhanced pinouts for address, data, and control  
* Common mechanical template (cut corner marks pin 1; size fits cheap PCB panel rules)

The site documents mechanical layout, bus history, and a **KiCad** template for new boards.

Source: [Module template](https://rc2014.co.uk/1377/module-template/).

## Troubleshooting common issues

If the machine does not start:

1. **Visual check** — orientation of ICs, solder bridges, seating in the backplane.  
2. **Power** — correct 5 V and ground continuity.  
3. **Clock and reset** — activity on clock and clean reset.  
4. **ROM/RAM select** — jumpers match the intended map.  
5. **Serial** — baud, stop bits, and correct UART module for the ROM image.  

Official guides cover multimeter, logic probe, visual checks, and oscilloscope steps, plus CP/M bring-up notes.

Source: [Troubleshooting](https://rc2014.co.uk/troubleshooting/).

## Applications of RC2014 systems

People use RC2014 systems for:

* Learning Z80 assembly and BASIC  
* CP/M and RomWBW software  
* Custom I/O, storage, and video modules  
* Retro contests and educational demos  

There is no single “application list” page; community builds appear on the blog, forums, and third-party sites.

## Enclosures

Official and third-party cases exist (backplane enclosures, front panels, and custom builds). One documented example is **RCade**: a Picade-style desktop cabinet adapted for an RC2014 (keyboard, display, and power integration).

Source: [RCade enclosure example](https://rc2014.co.uk/1727/rcade-an-arcade-cabinet-for-rc2014/).  
Also see backplanes and enclosures on [z80kits.com](https://z80kits.com/) and [rc2014.co.uk](https://rc2014.co.uk/).

## Using serial terminals

You need a **terminal** to operate almost every RC2014 firmware image:

* USB–serial adapters to a PC terminal program  
* Dedicated serial terminal modules (for example Pi Pico / RP2040 VGA terminals on the modules list)  

Match **baud**, **data/parity/stop**, and **flow control** to the ROM and serial module. Wrong serial settings look like a “dead” machine.

## Related

* [Operation](Operation)  
* [Electronics](Electronics)  
* [Assembly instructions](Assembly-Instructions)  
* [Home](Home)

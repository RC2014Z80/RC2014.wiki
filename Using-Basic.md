Microsoft BASIC 4.7 comes in 2 variations for the RC2014; 32k or 56k.  The 32k BASIC will run on the RC2014 Mini, RC2014 Classic, RC2014 Plus and RC2014 Pro, but 56k BASIC will only run on a RC2014 Pro or an expanded Classic or Plus.

This particular implementation was modified from Nascom 2 BASIC by Grant Searle and has been used here with his kind permission.  The hardware specific code from the Nascom implemention has been stripped out to form a more generic BASIC, and a few extra commands have been added in.  Details on this can be found on [Grant Searles website here](http://searle.hostei.com/grant/z80/SimpleZ80.html#RomBasic).

The source code can be found here for the [32k BASIC](http://searle.hostei.com/grant/z80/SimpleZ80_32K.html) (“R”) and here for the [56k BASIC](http://searle.hostei.com/grant/z80/SimpleZ80.html#RomFiles) (“K”)as used in the RC2014 Mini and RC2014 Classic – both of which use a 68B50 ACIA.  The serial routine for the SIO/2 found in the RC2014 Plus and RC2014 Pro has been modified from Grants code and this can be downloaded from the [Factory ROM GitHub](https://github.com/RC2014Z80/RC2014/tree/master/ROMs/Factory) page, designated as “2” for 32k and “4” for 56k.

The original Nascom 2 BASIC manual can be found [here](http://www.nascomhomepage.com/pdf/Basic.pdf).

When you first boot in to BASIC, you are greeted with

```
Z80 SBC By Grant Searle

Memory top?
```
Simply hit return to accept the full amount of memory.  You will then see the following prompt
```
Z80 BASIC Ver 4.7b
Copyright (C) 1978 by Microsoft
56958 Bytes free          (or 32382 Bytes free for 32k BASIC)
Ok
```
You’re now running BASIC!

From here, you can write your own BASIC programs, or paste in any of a number of [example programs](https://github.com/RC2014Z80/RC2014/tree/master/BASIC-Programs) written in BASIC, and you can upload programs written in C or assembly and compiled with [Z88DK](https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK#basic) to your RC2014 using the [hexload program](https://github.com/RC2014Z80/RC2014/tree/master/BASIC-Programs/hexload).
# Introduction

FUZIX for the SBC09 comprises:
- a disk image that is written directly to an SD Card
- a kernel image that is loaded from ROM
- a boot loader that is part of the MiniMOS

Most of the porting work was done by Dominic Beesley (thanks!)

# Dependencies

The following dependencies are needed for FUZIX, which can be installed with apt:
* lwtools
* gcc6809

# Building the FUZIX SBC09 Kernel and Disk Image

```
git clone https://github.com/hoglet67/FUZIX.git
cd FUZIX
git checkout dev-sbc09
make all
make diskimage
```
This will end with an error:
```
make: *** [diskimage] Error 2
```
but the disk image should have been created:
```
Images/sbc09:
-rw-rw-r-- 1 dmb dmb 6291456 Jul  5 18:38 filesys.img
```
This needs to be written directly to an SD Card
```
dd if=Images/sbc09/filesys.img of=/dev/sdcard
```
Replace /dev/sdcard with the actual device file of the SD Card (e.g. /dev/sdc1) and make sure it's unmounted!

ALL DATA ON THE SD CARD WILL BE LOST

The Kernel (Kernel/fuzix.bin) is used in the boot ROM.

# Including FUZIX in the Mini MOS/BBC BASIC

The Mini MOS now includes the FUZIX boot loader code (which runs if jumper JP3 is fitted).

When the Mini MOS/BBC BASIC ROM image is built, as long as FUZIX and beeb6809 are checked out in the same directory. the the FUZIX kernel will be appended to ROM image.


# Testing

The Mini MOS will attempt to boot FUZIX if jumper J3 is fittes.  The J1/J2 jumper positions do not matter. FUZIX should run with either a 6809 or a 6309 processor.

Put the ROM and sdcard into the SBC09.

Connect a terminal to the serial port at 115200 baud.

Power on, and you should see:
```
FUZIX Boot Rom for SBC09

Copying Kernel Image from ROM to RAM

Starting image at 00 0200

FUZIX version 0.4pre1
Copyright (c) 1988-2002 by H.F.Bower, D.Braun, S.Nitschke, H.Peraza
Copyright (c) 1997-2001 by Arcady Schekochikhin, Adriano C. R. da Cunha
Copyright (c) 2013-2015 Will Sowerbutts <will@sowerbutts.com>
Copyright (c) 2014-2022 Alan Cox <alan@etchedpixels.co.uk>
Devboot
Bitter+SBC09 platform Copyright (c) 2022 Dominic Beesley
512kB total RAM, 448kB available to processes (15 processes max)
Enabling interrupts ...�ok.
SD drive 0: hda: hda1 
Mounting root fs (root_dev=1, ro): fp->s_mounted=0x31C6, fp->s_isize=0x0100, fp->s_fsize=0x3000
OK
Starting /init
2 buffers reclaimed from discard
init version 0.9.0ac#1
Checking root file system.
Current date is Sun 2022-12-18
Enter new date: 
Invalid date.
Enter new date: 
Current time is 17:18:47
Enter new time: 

 ^ ^
 n n   Fuzix 0.3.1
 >@<
       Welcome to Fuzix
 m m

login: root

Welcome to FUZIX.
# /usr/games/advent

Do you want to restore a saved game? (Y/N) n
Welcome to adventure!!  Would you like instructions?
>yes
Somewhere nearby is Colossal Cave, where others have found fortunes in
treasure and gold, though it is rumored that some who enter are never seen
again.  Magic is said to work in the cave.  I will be your eyes and hands.
Direct me with commands of 1 or 2 words.  I should warn you that I look at
only the first five letters of each word, so you'll have to enter

"Northeast" as "ne" to distinguish it from "North".  (Should you get stuck,
type "help" for some general hints).

This program was originally developed by Willie Crowther. Most of the
features of the current program were added by Don Woods.  This version,
written in BDS 8080 C was adapted by Jay R. Jaeger and was later ported to
MSC V5.1 on the IBM/PC by Bob Withers and then to Fuzix by Alan Cox.

You are inside a building, a well house for a large spring.

There are some keys on the ground here.
There is a shiny brass lamp nearby.
There is tasty food here.
There is a bottle of water here.
>
```
The default root password is blank.

Don't forget to run shutdown before powering off:
```
# shutdown
Halted.
```
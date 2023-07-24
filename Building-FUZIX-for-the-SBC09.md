# Introduction

NOTE: this page is out of date and needs updating. There is no longer a seperate ROM image for FUZIX, as the FUZIX boot loader is now included in BBC BASIC.

FUZIX for the SBC09 comprises:
- a disk image that is written directly to an SD Card
- a ROM image that is programmed into FLASH

Most of the porting work was done by Dominic Beesley (thanks!)

# Dependencies

You'll first need to follow the instructions in [[Building BBC BASIC for the SBC09]]:
* install the dependencies listed there
* build asm6809 from the source provided in the beeb6809 project

The following additional dependencies are needed for FUZIX, which can be installed with apt:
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

# Building the FUZIX SBC09 Boot ROM

The FUZIX boot ROM consists of:
- a boot loader (at offset 16384 in the ROM)
- the FUZIX kernel (at offset 32768 in the ROM)

To build the boot loader:
```
git clone https://github.com/hoglet67/sbc09
cd sbc09
git checkout cpld
cd fuzix-boot
make
```
This will create a 16KB boot loader image:
```
build/fuzix-boot.bin
```

# Programming the Boot ROM and Kernel

The SBC09 board supports several different size ROMs:
* SST39SF010A (128KB)
* SST39SF020A (256KB)
* SST39SF040 (512KB)

The 16K boot loader image should be programmed at offset 16384 within the ROM.

The Fuzix Kernel now needs to be programmed at offset 32768 within the ROM:
- the FUZIX Kernal can be found in the FUZIX repository at: Kernel/fuzix.bin

Alternatively you can make a single ROM image that is correctly padded:
```
dd if=/dev/zero of=blank bs=16384 count=1
cat blank build/fuzix-boot.bin ../../FUZIX/Kernel/fuzix.bin > FUZIX.BIN
```
This can be programmed at offset 0 in the ROM.

# Testing

FUZIX should run with either a 6809 or a 6309, and the J1/2/3 jumper positions do not matter.

Put the ROM and sdcard into the SBC09.

Connect a terminal to the serial port at 9600 baud.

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
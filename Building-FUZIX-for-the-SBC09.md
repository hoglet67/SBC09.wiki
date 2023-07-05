# Introduction

FUZIX for the SBC09 comprises:
- a disk image that is written directly to an SD Card
- a ROM image that is programmed into FLASH

# Dependencies

You'll first need to follow the instructions in [[Building BBC BASIC for the SBC09]]:
* install the dependencies listed there
* build asm6809 from the source provided in the beeb6809 project

The following additional dependencies are needed for FUZIX, which can be installed with apt:
* lwtools
* gcc6809

# Building the FUZIX SBC09 Disk Image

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
Replace /dev/sdcard with the device file of the SD Card, and make sure it's unmounted!

# Building the FUZIX SBC09 Boot ROM

```
git clone https://github.com/hoglet67/sbc09
cd sbc09
git checkout cpld
cd fuzix-boot
make
```
This will create a 16KB boot ROM image:
```
build/fuzix-boot.bin
```

# Programming the Boot ROM and Kernel

The SBC09 board supports several different size ROMs:
* SST39SF010A (128KB)
* SST39SF020A (256KB)
* SST39SF040 (512KB)

The 16K ROM image should be programmed at offset 16384 within the ROM.

The Fuzix Kernel now needs to be programmed at offset 32768 within the ROM:
- the FUZIX Kernal can be found in the FUZIX repository at: Kernel/fuzix.bin

Alternatively you can make a single ROM image that is correctly padded:
```
dd if=/dev/zero of=blank bs=16384 count=1
cat blank build/fuzix-boot.bin ../../FUZIX/Kernel/fuzix.bin > FUZIX.BIN
```
This can be programmed at offset 0 in the ROM.

# Testing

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
# 
```
The default root password is blank.


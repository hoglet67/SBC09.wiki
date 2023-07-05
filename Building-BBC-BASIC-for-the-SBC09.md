# Introduction

The development work on the 6809 BBC BASIC was done by Dominic Beesley (thanks!)

# Dependencies

The following dependencies can be installed with apt:
* git
* make
* perl
* autoconf
* gcc

# Building BBC BASIC for the SBC09

The SBC09 build of 6809/6309 BBC Basic for the SBC09 includes a mini-MOS.

Start by cloning the beeb6809 repository and checking out the sbc09 branch:
```
git clone https://github.com/hoglet67/beeb6809.git
cd beeb6809
git checkout sbc09
```
Now build the custom version of asm6809:
```
cd tools/asm6809-2.9.1-dom-warn-error
autoconf
./configure
make
sudo make install
cd ../..
```
This will install asm6809 to /usr/local/bin

Check it's the correct version with the -R option:
```
$ asm6809 --version
asm6809 2.10
Copyright (C) 2017 Ciaran Anscomb
License: GNU GPL version 3 or later <http://www.gnu.org/licenses/gpl-3.0.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
$ asm6809 --help
Usage: asm6809 [OPTION]... SOURCE-FILE...
Assembles 6809/6309 source code.

  -B, --bin         output to binary file (default)
  -D, --dragondos   output to DragonDOS binary file
  -C, --coco        output to CoCo segmented binary file
  -S, --srec        output to Motorola SREC file
  -H, --hex         output to Intel hex record file
  -e, --exec=ADDR   EXEC address (for output formats that support one)

  -8,
  -9, --6809                  use 6809 ISA (default)
  -3, --6309                  use 6309 ISA (6809 with extensions)
  -d, --define=SYM[=NUMBER]   define a symbol
      --setdp=VALUE           initial value assumed for DP [undefined]

  -o, --output=FILE    set output filename
  -l, --listing=FILE   create listing file
  -s, --symbols=FILE   create symbol table

  -q, --quiet     don't warn about illegal (but working) code
  -v, --verbose   warn about explicitly inefficient code

      --help      show this help
      --version   show program version

  -R  --relinc    treat include/includebin filenames as being relative to the
                  current file
If more than one SOURCE-FILE is specified, they are assembled as though
they were all in one file.
```
Now build the the sbc09 ROMs:
```
make all_sbc09
```
If that's successful, then the following files will have been created:
```
SBC09/rom-dev/BBCBASIC:
total 7940
-rw-rw-r-- 1 dmb dmb   32768 Jul  5 18:11 SBC6309EBAS_68681.BIN
-rw-rw-r-- 1 dmb dmb 1259349 Jul  5 18:11 SBC6309EBAS_68681.lst
-rw-rw-r-- 1 dmb dmb   87852 Jul  5 18:11 SBC6309EBAS_68681.sym
-rw-rw-r-- 1 dmb dmb   16384 Jul  5 18:11 SBC6309EBAS.BIN
-rw-rw-r-- 1 dmb dmb 1230361 Jul  5 18:11 SBC6309EBAS.lst
-rw-rw-r-- 1 dmb dmb   81402 Jul  5 18:11 SBC6309EBAS.sym
-rw-rw-r-- 1 dmb dmb   32768 Jul  5 18:11 SBC6309NBAS_68681.BIN
-rw-rw-r-- 1 dmb dmb 1259349 Jul  5 18:11 SBC6309NBAS_68681.lst
-rw-rw-r-- 1 dmb dmb   87852 Jul  5 18:11 SBC6309NBAS_68681.sym
-rw-rw-r-- 1 dmb dmb   16384 Jul  5 18:11 SBC6309NBAS.BIN
-rw-rw-r-- 1 dmb dmb 1230361 Jul  5 18:11 SBC6309NBAS.lst
-rw-rw-r-- 1 dmb dmb   81402 Jul  5 18:11 SBC6309NBAS.sym
-rw-rw-r-- 1 dmb dmb   32768 Jul  5 18:11 SBC6809BAS_68681.BIN
-rw-rw-r-- 1 dmb dmb 1242234 Jul  5 18:11 SBC6809BAS_68681.lst
-rw-rw-r-- 1 dmb dmb   86472 Jul  5 18:11 SBC6809BAS_68681.sym
-rw-rw-r-- 1 dmb dmb   16384 Jul  5 18:11 SBC6809BAS.BIN
-rw-rw-r-- 1 dmb dmb 1232033 Jul  5 18:11 SBC6809BAS.lst
-rw-rw-r-- 1 dmb dmb   81552 Jul  5 18:11 SBC6809BAS.sym
```
The versions without the _68681 prefix are for the Jeff Trantor 6809 board, so can be ignored.

The .BIN files are 32KB ROM images:
* SBC6809BAS_68681.BIN is built for the 6809 CPU
* SBC6309EBAS_68681.BIN is built for the 6309 CPU and defaults to Emulation mode
* SBC6309NBAS_68681.BIN is built for the 6309 CPU and defaults to Native mode

The SBC09 board supports several different size ROMs:
* SST39SF010A (128KB)
* SST39SF020A (256KB)
* SST39SF040 (512KB)

In all cases the 32KB ROM image should be programmed at offset 0 within the ROM.

The contents of the rest of the ROM do not matter.
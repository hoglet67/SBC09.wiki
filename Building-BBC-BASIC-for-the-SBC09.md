# Introduction

This section walks ou through creating the combined ROM image for SBC09 that includes:
- BBC BASIC (at offset 0x00000 in the ROM)
- Mini MOS (at offset 0x04000 in the ROM)
- FUZIX Kernel (at offset 0x8000 in the ROM)

The development work on the 6809 BBC BASIC and FUZIX was done by Dominic Beesley (thanks!)

The FUZIX part is optional: if the FUZIX Kernel is found, then it will be included in the ROM. The FUZIX and beeb6809 directories must be siblings in the same parent directory, otherwise the build process will not find the FUZIX Kernel.

This guide assumed a Linux machine is used for the build.

# Dependencies

The following dependencies can be installed with your package manager (e.g. apt-get install xxx):
* git
* make
* perl
* autoconf
* gcc

If you want to include support for FUZIX, you must complete the FUZIX build steps as well, before continuing. See [[Building BBC BASIC for the SBC09]] for detailed instructions.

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
cd tools/asm6809-2.12-dom-warn-error
autoreconf
./configure
make
sudo make install
cd ../..
```
This will install asm6809 to /usr/local/bin

Check it's the correct version with the -R option:
```
$ asm6809 --version
asm6809 2.12-DB rel, warn, error
Copyright (C) 2018 Ciaran Anscomb
License: GNU GPL version 3 or later <http://www.gnu.org/licenses/gpl-3.0.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
```
```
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
  -E, --exports=FILE   create exports table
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

# Testing

Put the ROM and sdcard into the SBC09.

Connect a terminal to the serial port at 115200 baud, with RTS/CTS flow control.

The jumpers are used as follows:
* J1 - if fitted, enable the MMU
* J2 - if fitted, MMU uses 8KB blocks, else MMU uses 16MB blocks

Currently BBC BASIC doesn't make any use of the MMU, but will work with it enabled or disabled.

Power on, and you should see:
```
SBC6309N f54a1aa

MMU Enabled, 8KB block size

>
```
Here's a small test program that should flash the User LED:
```
   10 D=1000
   20 REPEAT
   30 FOR A=1 TO D:NEXT
   40 ?&FE0E=4
   50 FOR A=1 TO D:NEXT
   60 ?&FE0F=4
   70 UNTIL FALSE
```
Copy and Paste it into the terminal then type RUN

(all BBC BASIC keywords need to be in capitals)

Press Esc to exit.

Here's CLOCKSP, a standard BBc BASIC Benchmark:
```
   10 REM > ClockSp 2.10
   20 REM Calculate CPU clock speed
   30 PRINT"BBC BASIC CPU Timing Program"
   40 A%=0:T%=TIME+50:REPEATA%=A%+1:UNTILTIME>T%
   50 Z%=0:B%=1:C%=100:D%=510:F%=3:F=1/10
   60 REPEAT:C%=C%*10:D%=D%*10:F%=F%*10:F=F*10:A%=A%DIV10:UNTILA%<50
   70 Z=Z%:I=Z+0.5:B=B%:S=B:C=C%:T=C+0.5:D=D%:E=D+0.5
   80 PRINT"Real REPEAT loop    ";:T%=TIME:A=I:REPEATA=A+S:UNTILA>T:T%=TIME-T%:L%=F*40600/T%:PROCp(L%)
   90 PRINT"Variant REPEAT loop ";:T%=TIME:A=Z:REPEATA=A+B:UNTILA>C:T%=TIME-T%:M%=F*40600/T%:PROCp(M%)
  100 PRINT"Integer REPEAT loop ";:T%=TIME:A%=Z%:REPEATA%=A%+B%:UNTILA%>C%:T%=TIME-T%:N%=F*23900/T%:PROCp(N%)
  110 PRINT"Real FOR loop       ";:T%=TIME:FORA=I TO E STEP S:NEXT:T%=TIME-T%:O%=F*51000/T%:PROCp(O%)
  120 PRINT"Variant FOR loop    ";:T%=TIME:FORA=Z TO D STEP B:NEXT:T%=TIME-T%:P%=F*51000/T%:PROCp(P%)
  130 PRINT"Integer FOR loop    ";:T%=TIME:FORA%=Z% TO D% STEP B%:NEXT:T%=TIME-T%:Q%=F*17728.6/T%:PROCp(Q%)
  140 PRINT"Trig/Log test       ";:IFCOS0=0:PRINTSPC4"<none>":R%=0
  150 IFCOS0<>0:A=1:T%=TIME:FORJ%=1 TO F%:A=TAN(ATN(EXP(LN(SQR(A*A)))))+1:NEXT:T%=TIME-T%:R%=F*68600/T%:PROCp(R%)
  160 PRINT"String manipulation ";
  170 T%=TIME:A$="STRINGMANIPULATIONTEST":FORA%=0TOF%*4:A$=RIGHT$(MID$(A$,LENA$/2,LENA$/4+1)+RIGHT$(A$,LENA$/4)+MID$(A$,LENA$/2,2)+LEFT$(A$,LENA$/4)+MID$(A$,LENA$/4,LENA$/4+1),LENA$):NEXT:T%=TIME-T%:S%=F*72750/T%:PROCp(S%)
  180 PRINT"Procedure call      ";:T%=TIME:FORA%=Z% TO D%:PROCtest:NEXT:T%=TIME-T%:U%=F*80300/T%:PROCp(U%)
  190 PRINT"GOSUB call          ";:T%=TIME:FORA%=Z% TO D%:GOSUB280:NEXT:T%=TIME-T%:V%=F*85000/T%:PROCp(V%)
  200 PRINT"Unweighted Average  ";
  210 IF R%:PROCp((L%+M%+N%+O%+P%+Q%+R%+S%+U%+V%)/(100/10))
  220 IF R%=0:PROCp((L%+M%+N%+O%+P%+Q%+S%+U%+V%)/(90/10))
  230 PRINT'"Compared to a 2.00MHz BBC B"
  240 END
  250 :
  260 DEFPROCtest:ENDPROC
  270 :
  280 RETURN
  290 :
  300 DEFPROCp(T%):PRINTRIGHT$("     "+STR$(T%DIV100),6);".";RIGHT$("0"+STR$(T%),2);"MHz";CHR$8:ENDPROC
  310 :
  320 REM This is calibrated against a BBC Model B with no second processor,
  330 REM running BASIC II and with almost all interupts turned off using:
  340 REM ?&FE4E=&3F. This gives 2.00MHz.
  350 :
  360 REM ClockSp4 is calibrated against 65c12 BASIC IV on a Master.
  370 :
  380 REM v2.00 15-Mar-2002 Recalibrates itself for faster systems
  390 REM v2.01 07-Mar-2006 Corrected error in string test
  400 REM v2.10 23-Nov-2020 Separate forced real and variant variable tests
  410 :
```
Copy and Paste it into the terminal then type RUN
```
>RUN
BBC BASIC CPU Timing Program
Real REPEAT loop         3.71MHz
Variant REPEAT loop      3.71MHz
Integer REPEAT loop      3.66MHz
Real FOR loop            3.27MHz
Variant FOR loop         3.27MHz
Integer FOR loop         3.72MHz
Trig/Log test            7.17MHz
String manipulation      3.98MHz
Procedure call           3.83MHz
GOSUB call               3.59MHz
Unweighted Average       3.99MHz

Compared to a 2.00MHz BBC B
>
```
The 100Hz timer is is provided by the Mini-MOS using a timer in the UART.

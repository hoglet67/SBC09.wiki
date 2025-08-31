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
make TARGET=sbc09 ENDIANFLAG=-X diskimage
```
The disk image should have been created:
```
Images/sbc09:
-rw-rw-r-- 1 dmb dmb 40017920 Aug 31 11:12 disk.img
-rw-rw-r-- 1 dmb dmb 40018944 Aug 31 11:12 emu-ide.img
-rw-rw-r-- 1 dmb dmb  8388608 Aug 31 11:12 filesys8.img
-rw-rw-r-- 1 dmb dmb 33553920 Aug 31 11:12 filesys.img
```
This needs to be written directly to an SD Card
```
dd if=Images/sbc09/disk.img of=/dev/sdcard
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
# Filesystem content
```

# ls -Rl /
/:
drwxr-xr-x   2 root     root         4096 Aug 31 10:12 bin
drwxr-xr-x   2 root     root         3584 Aug 31 10:12 dev
drwxr-xr-x   2 root     root          512 Aug 31 10:12 etc
-rwxr-xr-x   1 root     root        14716 Aug 31 10:12 init
drwxr-xr-x   2 root     root          512 Aug 31 10:12 mnt
drwx--x---   2 root     root          512 Aug 31 10:12 root
drwxrwxrwt   2 root     root          512 Aug 31 10:12 tmp
drwxr-xr-x  10 root     root          512 Aug 31 10:12 usr
drwxr-xr-x   5 root     root          512 Aug 31 10:12 var

/bin:
-rwxr-xr-x   1 root     root         7581 Aug 31 10:12 banner
-rwxr-xr-x   1 root     root          650 Aug 31 10:12 basename
-rwxr-xr-x   1 root     root         8728 Aug 31 10:12 bd
-rwxr-xr-x   3 root     root         1806 Aug 31 10:12 border
-rwxr-xr-x   1 root     root        22305 Aug 31 10:12 cal
-rwxr-xr-x   1 root     root         1800 Aug 31 10:12 cat
-rwxr-xr-x   1 root     root         3776 Aug 31 10:12 chgrp
-rwxr-xr-x   1 root     root        13660 Aug 31 10:12 chmem
-rwxr-xr-x   1 root     root         4274 Aug 31 10:12 chmod
-rwxr-xr-x   1 root     root         3823 Aug 31 10:12 chown
-rwxr-xr-x   1 root     root        10054 Aug 31 10:12 cksum
-rwxr-xr-x   1 root     root         6722 Aug 31 10:12 cmp
-rwxr-xr-x   3 root     root        18526 Aug 31 10:12 cp
-rwxr-xr-x   1 root     root        10773 Aug 31 10:12 cu
-rwxr-xr-x   1 root     root        11827 Aug 31 10:12 cut
-rwxr-xr-x   1 root     root        13864 Aug 31 10:12 date
-rwxr-xr-x   1 root     root        16719 Aug 31 10:12 dd
-rwxr-xr-x   1 root     root         4112 Aug 31 10:12 decomp16
-rwxr-xr-x   1 root     root        14459 Aug 31 10:12 df
-rwxr-xr-x   1 root     root          554 Aug 31 10:12 dirname
-rwxr-xr-x   4 root     root        27242 Aug 31 10:12 dosdel
-rwxr-xr-x   4 root     root        27242 Aug 31 10:12 dosdir
-rwxr-xr-x   4 root     root        27242 Aug 31 10:12 dosread
-rwxr-xr-x   4 root     root        27242 Aug 31 10:12 doswrite
-rwxr-xr-x   1 root     root         9034 Aug 31 10:12 du
-rwxr-xr-x   1 root     root         1750 Aug 31 10:12 echo
-rwxr-xr-x   1 root     root        18593 Aug 31 10:12 ed
-rwxr-xr-x   1 root     root        10770 Aug 31 10:12 env
-rwxr-xr-x   1 root     root        13894 Aug 31 10:12 factor
-rwxr-xr-x   1 root     root          267 Aug 31 10:12 false
-rwxr-xr-x   1 root     root        15626 Aug 31 10:12 fdisk
-rwxr-xr-x   1 root     root        11400 Aug 31 10:12 fgrep
-rwxr-xr-x   1 root     root        15488 Aug 31 10:12 flashrom
-rwxr-xr-x   1 root     root         8054 Aug 31 10:12 free
-rwxr-xr-x   1 root     root        14202 Aug 31 10:12 fsck
-rwxr-xr-x   1 root     root        19496 Aug 31 10:12 fsck-fuzix
-rwxr-xr-x   1 root     root        26760 Aug 31 10:12 fsh
-rwxr-xr-x   1 root     root         9561 Aug 31 10:12 gptparse
-rwxr-xr-x   1 root     root        15310 Aug 31 10:12 grep
-rwxr-xr-x   1 root     root         3646 Aug 31 10:12 groups
-rwxr-xr-x   3 root     root         2185 Aug 31 10:12 halt
-rwxr-xr-x   2 root     root        13306 Aug 31 10:12 hd
-rwxr-xr-x   1 root     root         2329 Aug 31 10:12 head
-rwxr-xr-x   1 root     root         9906 Aug 31 10:12 id
-rwxr-xr-x   3 root     root         1806 Aug 31 10:12 ink
-rwxr-xr-x   1 root     root         1373 Aug 31 10:12 kbdrate
-rwxr-xr-x   1 root     root         2798 Aug 31 10:12 kill
-rwxr-xr-x   1 root     root         2221 Aug 31 10:12 killall
-rwxr-xr-x   1 root     root        16328 Aug 31 10:12 less
-rwxr-xr-x   1 root     root        17622 Aug 31 10:12 ll
-rwxr-xr-x   3 root     root        18526 Aug 31 10:12 ln
-rwxr-xr-x   1 root     root         2273 Aug 31 10:12 logname
-rwxr-xr-x   1 root     root        25167 Aug 31 10:12 ls
-rwxr-xr-x   1 root     root        29204 Aug 31 10:12 mail
-rwxr-xr-x   1 root     root        20911 Aug 31 10:12 man
-rwxr-xr-x   1 root     root         2272 Aug 31 10:12 mkdir
-rwxr-xr-x   1 root     root          547 Aug 31 10:12 mkfifo
-rwxr-xr-x   1 root     root        13546 Aug 31 10:12 mkfs
-rwxr-xr-x   1 root     root         2095 Aug 31 10:12 mknod
-rwxr-xr-x   1 root     root        10684 Aug 31 10:12 mode
-rwxr-xr-x   1 root     root        10318 Aug 31 10:12 more
-rwxr-xr-x   1 root     root        14214 Aug 31 10:12 mount
-rwxr-xr-x   3 root     root        18526 Aug 31 10:12 mv
-rwxr-xr-x   1 root     root         8768 Aug 31 10:12 nvtool
-rwxr-xr-x   2 root     root        13306 Aug 31 10:12 od
-rwxr-xr-x   1 root     root         7087 Aug 31 10:12 pagesize
-rwxr-xr-x   3 root     root         1806 Aug 31 10:12 paper
-rwxr-xr-x   1 root     root        15737 Aug 31 10:12 passwd
-rwxr-xr-x   1 root     root          609 Aug 31 10:12 printenv
-rwxr-xr-x   1 root     root         2722 Aug 31 10:12 prtroot
-rwxr-xr-x   1 root     root        25110 Aug 31 10:12 ps
-rwxr-xr-x   1 root     root         2257 Aug 31 10:12 pwd
-rwxr-xr-x   3 root     root         2185 Aug 31 10:12 reboot
-rwxr-xr-x   1 root     root        13711 Aug 31 10:12 remount
-rwxr-xr-x   1 root     root         1820 Aug 31 10:12 rm
-rwxr-xr-x   1 root     root         2509 Aug 31 10:12 rmdir
-rwxr-xr-x   1 root     root        22943 Aug 31 10:12 sed
-rwxr-xr-x   1 root     root         9029 Aug 31 10:12 seq
-rwxr-xr-x   1 root     root         9609 Aug 31 10:12 setboot
-rwxr-xr-x   1 root     root        23576 Aug 31 10:12 setdate
-rwxr-xr-x   1 root     root        24202 Aug 31 10:12 sh
-rwxr-xr-x   3 root     root         2185 Aug 31 10:12 shutdown
-rwxr-xr-x   1 root     root         7836 Aug 31 10:12 sleep
-rwxr-xr-x   1 root     root        10989 Aug 31 10:12 sort
-rwxr-xr-x   1 root     root         7692 Aug 31 10:12 ssh
-rwxr-xr-x   1 root     root        22293 Aug 31 10:12 stty
-rwxr-xr-x   1 root     root        12906 Aug 31 10:12 su
-rwxr-xr-x   1 root     root         3149 Aug 31 10:12 substroot
-rwxr-xr-x   1 root     root         1469 Aug 31 10:12 sum
-rwxr-xr-x   1 root     root         8798 Aug 31 10:12 swapon
-rwxr-xr-x   1 root     root          278 Aug 31 10:12 sync
-rwxr-xr-x   1 root     root        13843 Aug 31 10:12 tail
-rwxr-xr-x   1 root     root        18353 Aug 31 10:12 tar
-rwxr-xr-x   1 root     root          997 Aug 31 10:12 tee
-rwxr-xr-x   1 root     root         1863 Aug 31 10:12 telinit
-rwxr-xr-x   1 root     root        13489 Aug 31 10:12 termcap
-rwxr-xr-x   1 root     root        12112 Aug 31 10:12 tget
-rwxr-xr-x   1 root     root         8482 Aug 31 10:12 touch
-rwxr-xr-x   1 root     root         1700 Aug 31 10:12 tr
-rwxr-xr-x   1 root     root          267 Aug 31 10:12 true
-rwxr-xr-x   1 root     root         8178 Aug 31 10:12 ue
-rwxr-xr-x   1 root     root        12517 Aug 31 10:12 umount
-rwxr-xr-x   1 root     root         2871 Aug 31 10:12 uname
-rwxr-xr-x   1 root     root        11123 Aug 31 10:12 uniq
-rwxr-xr-x   1 root     root        18047 Aug 31 10:12 uptime
-rwxr-xr-x   2 root     root        17224 Aug 31 10:12 users
-rwxr-xr-x   1 root     root        15837 Aug 31 10:12 uud
-rwxr-xr-x   1 root     root        10871 Aug 31 10:12 uue
-rwxr-xr-x   2 root     root        13973 Aug 31 10:12 vi
-rwxr-xr-x   2 root     root        13973 Aug 31 10:12 vile
-rwxr-xr-x   1 root     root        10697 Aug 31 10:12 wc
-rwxr-xr-x   1 root     root         9044 Aug 31 10:12 which
-rwxr-xr-x   2 root     root        17224 Aug 31 10:12 who
-rwxr-xr-x   1 root     root         2272 Aug 31 10:12 whoami
-rwxr-xr-x   1 root     root        11051 Aug 31 10:12 write
-rwxr-xr-x   1 root     root        10740 Aug 31 10:12 xargs
-rwxr-xr-x   1 root     root          365 Aug 31 10:12 yes

/dev:
brw-rw-rw-   1 root     root       8,0    Aug 31 10:12 dw0
brw-rw----   1 root     root       1,0    Aug 31 10:12 fd0
brw-rw----   1 root     root       1,1    Aug 31 10:12 fd1
brw-rw----   1 root     root       1,2    Aug 31 10:12 fd2
brw-rw----   1 root     root       1,3    Aug 31 10:12 fd3
crw-------   1 root     root       4,8    Aug 31 10:12 gpio
brw-rw----   1 root     root       0,0    Aug 31 10:12 hda
brw-rw----   1 root     root       0,1    Aug 31 10:12 hda1
brw-rw----   1 root     root       0,10   Aug 31 10:12 hda10
brw-rw----   1 root     root       0,11   Aug 31 10:12 hda11
brw-rw----   1 root     root       0,12   Aug 31 10:12 hda12
brw-rw----   1 root     root       0,13   Aug 31 10:12 hda13
brw-rw----   1 root     root       0,14   Aug 31 10:12 hda14
brw-rw----   1 root     root       0,15   Aug 31 10:12 hda15
brw-rw----   1 root     root       0,2    Aug 31 10:12 hda2
brw-rw----   1 root     root       0,3    Aug 31 10:12 hda3
brw-rw----   1 root     root       0,4    Aug 31 10:12 hda4
brw-rw----   1 root     root       0,5    Aug 31 10:12 hda5
brw-rw----   1 root     root       0,6    Aug 31 10:12 hda6
brw-rw----   1 root     root       0,7    Aug 31 10:12 hda7
brw-rw----   1 root     root       0,8    Aug 31 10:12 hda8
brw-rw----   1 root     root       0,9    Aug 31 10:12 hda9
brw-rw----   1 root     root       0,16   Aug 31 10:12 hdb
brw-rw----   1 root     root       0,17   Aug 31 10:12 hdb1
brw-rw----   1 root     root       0,26   Aug 31 10:12 hdb10
brw-rw----   1 root     root       0,27   Aug 31 10:12 hdb11
brw-rw----   1 root     root       0,28   Aug 31 10:12 hdb12
brw-rw----   1 root     root       0,29   Aug 31 10:12 hdb13
brw-rw----   1 root     root       0,30   Aug 31 10:12 hdb14
brw-rw----   1 root     root       0,31   Aug 31 10:12 hdb15
brw-rw----   1 root     root       0,18   Aug 31 10:12 hdb2
brw-rw----   1 root     root       0,19   Aug 31 10:12 hdb3
brw-rw----   1 root     root       0,20   Aug 31 10:12 hdb4
brw-rw----   1 root     root       0,21   Aug 31 10:12 hdb5
brw-rw----   1 root     root       0,22   Aug 31 10:12 hdb6
brw-rw----   1 root     root       0,23   Aug 31 10:12 hdb7
brw-rw----   1 root     root       0,24   Aug 31 10:12 hdb8
brw-rw----   1 root     root       0,25   Aug 31 10:12 hdb9
brw-rw----   1 root     root       0,32   Aug 31 10:12 hdc
brw-rw----   1 root     root       0,33   Aug 31 10:12 hdc1
brw-rw----   1 root     root       0,42   Aug 31 10:12 hdc10
brw-rw----   1 root     root       0,43   Aug 31 10:12 hdc11
brw-rw----   1 root     root       0,44   Aug 31 10:12 hdc12
brw-rw----   1 root     root       0,45   Aug 31 10:12 hdc13
brw-rw----   1 root     root       0,46   Aug 31 10:12 hdc14
brw-rw----   1 root     root       0,47   Aug 31 10:12 hdc15
brw-rw----   1 root     root       0,34   Aug 31 10:12 hdc2
brw-rw----   1 root     root       0,35   Aug 31 10:12 hdc3
brw-rw----   1 root     root       0,36   Aug 31 10:12 hdc4
brw-rw----   1 root     root       0,37   Aug 31 10:12 hdc5
brw-rw----   1 root     root       0,38   Aug 31 10:12 hdc6
brw-rw----   1 root     root       0,39   Aug 31 10:12 hdc7
brw-rw----   1 root     root       0,40   Aug 31 10:12 hdc8
brw-rw----   1 root     root       0,41   Aug 31 10:12 hdc9
brw-rw----   1 root     root       0,48   Aug 31 10:12 hdd
brw-rw----   1 root     root       0,49   Aug 31 10:12 hdd1
brw-rw----   1 root     root       0,58   Aug 31 10:12 hdd10
brw-rw----   1 root     root       0,59   Aug 31 10:12 hdd11
brw-rw----   1 root     root       0,60   Aug 31 10:12 hdd12
brw-rw----   1 root     root       0,61   Aug 31 10:12 hdd13
brw-rw----   1 root     root       0,62   Aug 31 10:12 hdd14
brw-rw----   1 root     root       0,63   Aug 31 10:12 hdd15
brw-rw----   1 root     root       0,50   Aug 31 10:12 hdd2
brw-rw----   1 root     root       0,51   Aug 31 10:12 hdd3
brw-rw----   1 root     root       0,52   Aug 31 10:12 hdd4
brw-rw----   1 root     root       0,53   Aug 31 10:12 hdd5
brw-rw----   1 root     root       0,54   Aug 31 10:12 hdd6
brw-rw----   1 root     root       0,55   Aug 31 10:12 hdd7
brw-rw----   1 root     root       0,56   Aug 31 10:12 hdd8
brw-rw----   1 root     root       0,57   Aug 31 10:12 hdd9
crw-------   1 root     root       4,7    Aug 31 10:12 i2c
crw-------   1 root     root       4,66   Aug 31 10:12 input
crw-rw----   1 root     root       4,1    Aug 31 10:12 kmem
crw-rw----   1 root     root       3,0    Aug 31 10:12 lp0
crw-rw----   1 root     root       3,1    Aug 31 10:12 lp1
crw-rw----   1 root     root       4,4    Aug 31 10:12 mem
crw-rw-rw-   1 root     root       4,65   Aug 31 10:12 net
crw-rw-rw-   1 root     root       4,0    Aug 31 10:12 null
crw-rw-rw-   1 root     root       4,3    Aug 31 10:12 proc
brw-rw----   1 root     root       8,0    Aug 31 10:12 rd0
brw-rw---x   1 root     root       8,1    Aug 31 10:12 rd1
brw-rw--w-   1 root     root       8,2    Aug 31 10:12 rd2
brw-rw--wx   1 root     root       8,3    Aug 31 10:12 rd3
crw-------   1 root     root       4,5    Aug 31 10:12 rtc
crw-r--r--   1 root     root       4,6    Aug 31 10:12 sys
crw-rw-rw-   1 root     root       2,0    Aug 31 10:12 tty
crw-rw----   1 root     root       2,1    Aug 31 10:18 tty1
crw-rw----   1 root     root       2,2    Aug 31 10:12 tty2
crw-rw----   1 root     root       2,3    Aug 31 10:12 tty3
crw-rw----   1 root     root       2,4    Aug 31 10:12 tty4
crw-rw----   1 root     root       2,5    Aug 31 10:12 tty5
crw-rw----   1 root     root       2,6    Aug 31 10:12 tty6
crw-rw----   1 root     root       2,7    Aug 31 10:12 tty7
crw-rw----   1 root     root       2,8    Aug 31 10:12 tty8
cr--r--r--   1 root     root       4,2    Aug 31 10:12 zero

/etc:
-rw-r--r--   1 root     root           27 Aug 31 10:12 fstab
-rw-r--r--   1 root     root           10 Aug 31 10:12 group
-rw-r--r--   1 root     root          308 Aug 31 10:12 inittab
-rw-r--r--   1 root     root           58 Aug 31 10:12 issue
-rw-r--r--   1 root     root           19 Aug 31 10:12 motd
-rw-r--r--   1 root     root           25 Aug 31 10:17 mtab
-rw-r--r--   1 root     root          124 Aug 31 10:12 netrc
-rw-r--r--   1 root     root           25 Aug 31 10:12 passwd
-rwxr-xr-x   1 root     root          142 Aug 31 10:12 rc
-rwxr-xr-x   1 root     root           46 Aug 31 10:12 rc.halt
-rwxr-xr-x   1 root     root           48 Aug 31 10:12 rc.reboot
-rw-r--r--   1 root     root           23 Aug 31 10:12 resolv.conf
-rw-r--r--   1 root     root         1272 Aug 31 10:12 termcap

/mnt:

/root:

/tmp:

/usr:
drwxr-xr-x   2 root     root         2048 Aug 31 10:12 bin
drwxr-xr-x   2 root     root          512 Aug 31 10:12 doc
drwxr-xr-x   3 root     root         2048 Aug 31 10:12 games
drwxr-xr-x  24 root     root         2560 Aug 31 10:12 include
drwxr-xr-x   3 root     root          512 Aug 31 10:12 lib
drwxr-xr-x  10 root     root          512 Aug 31 10:12 man
drwxr-xr-x   2 root     root          512 Aug 31 10:12 share
drwxr-xr-x   3 root     root          512 Aug 31 10:12 src

/usr/bin:
-rwxr-xr-x   2 root     root         5975 Aug 31 10:12 [
-rwxr-xr-x   1 root     root        22437 Aug 31 10:12 ac
-rwxr-xr-x   1 root     root         2150 Aug 31 10:12 accton
-rwxr-xr-x   1 root     root        18605 Aug 31 10:12 almanac
-rwxr-xr-x   1 root     root        25435 Aug 31 10:12 as09
-rwxr-xr-x   1 root     root        23538 Aug 31 10:12 at
-rwxr-xr-x   1 root     root        22092 Aug 31 10:12 atrun
-rwxr-xr-x   1 root     root        24383 Aug 31 10:12 calendar
-rwxr-xr-x   1 root     root         5352 Aug 31 10:12 clear
-rwxr-xr-x   1 root     root         5774 Aug 31 10:12 col
-rwxr-xr-x   1 root     root        10110 Aug 31 10:12 comm
-rwxr-xr-x   1 root     root        34809 Aug 31 10:12 cpp
-rwxr-xr-x   1 root     root        18018 Aug 31 10:12 cron
-rwxr-xr-x   1 root     root         7135 Aug 31 10:12 crypt
-rwxr-xr-x   1 root     root        38273 Aug 31 10:12 dc
-rwxr-xr-x   1 root     root        12409 Aug 31 10:12 deroff
-rwxr-xr-x   1 root     root        17512 Aug 31 10:12 diff
-rwxr-xr-x   1 root     root        13217 Aug 31 10:12 diff3
-rwxr-xr-x   1 root     root        13685 Aug 31 10:12 diffh
-rwxr-xr-x   1 root     root        12245 Aug 31 10:12 dig
-rwxr-xr-x   1 root     root         1506 Aug 31 10:12 dw
-rwxr-xr-x   1 root     root        16332 Aug 31 10:12 dwdate
-rwxr-xr-x   1 root     root         8048 Aug 31 10:12 dwgetty
-rwxr-xr-x   1 root     root        11429 Aug 31 10:12 dwterm
-rwxr-xr-x   1 root     root         9853 Aug 31 10:12 echoping
-rwxr-xr-x   1 root     root        17575 Aug 31 10:12 expr
-rwxr-xr-x   1 root     root        23141 Aug 31 10:12 fforth
-rwxr-xr-x   1 root     root        25498 Aug 31 10:12 find
-rwxr-xr-x   1 root     root        11169 Aug 31 10:12 gpiotool
-rwxr-xr-x   1 root     root         7681 Aug 31 10:12 htget
-rwxr-xr-x   1 root     root         3394 Aug 31 10:12 httpd
-rwxr-xr-x   1 root     root        12144 Aug 31 10:12 ifconfig
-rwxr-xr-x   1 root     root        13168 Aug 31 10:12 join
-rwxr-xr-x   1 root     root        13636 Aug 31 10:12 ld09
-rwxr-xr-x   1 root     root        10708 Aug 31 10:12 look
-rwxr-xr-x   1 root     root        24767 Aug 31 10:12 m4
-rwxr-xr-x   1 root     root        19894 Aug 31 10:12 make
-rwxr-xr-x   1 root     root         1879 Aug 31 10:12 makekey
-rwxr-xr-x   1 root     root         9018 Aug 31 10:12 mesg
-rwxr-xr-x   1 root     root        28553 Aug 31 10:12 netd-coconic
-rwxr-xr-x   1 root     root        28544 Aug 31 10:12 netd-lwwire
-rwxr-xr-x   1 root     root        13525 Aug 31 10:12 newgrp
-rwxr-xr-x   1 root     root        21280 Aug 31 10:12 ntpdate
-rwxr-xr-x   1 root     root         8929 Aug 31 10:12 pg
-rwxr-xr-x   1 root     root        13113 Aug 31 10:12 ping
-rwxr-xr-x   1 root     root        23672 Aug 31 10:12 pr
-rwxr-xr-x   1 root     root        15380 Aug 31 10:12 ptx
-rwxr-xr-x   1 root     root         8800 Aug 31 10:12 rev
-rwxr-xr-x   1 root     root         4078 Aug 31 10:12 split
-rwxr-xr-x   1 root     root         9150 Aug 31 10:12 sum
-rwxr-xr-x   1 root     root         8950 Aug 31 10:12 telnet
-rwxr-xr-x   2 root     root         5975 Aug 31 10:12 test
-rwxr-xr-x   1 root     root         9121 Aug 31 10:12 time
-rwxr-xr-x   1 root     root        32217 Aug 31 10:12 tinyirc
-rwxr-xr-x   1 root     root        12711 Aug 31 10:12 tsort
-rwxr-xr-x   1 root     root        22074 Aug 31 10:12 units
-rwxr-xr-x   1 root     root         9894 Aug 31 10:12 wall

/usr/doc:

/usr/games:
-rwxr-xr-x   1 root     root        16802 Aug 31 10:12 2048
-rwxr-xr-x   1 root     root        23314 Aug 31 10:12 adv01
-rwxr-xr-x   1 root     root        23023 Aug 31 10:12 adv02
-rwxr-xr-x   1 root     root        23101 Aug 31 10:12 adv03
-rwxr-xr-x   1 root     root        22926 Aug 31 10:12 adv04
-rwxr-xr-x   1 root     root        23044 Aug 31 10:12 adv05
-rwxr-xr-x   1 root     root        22765 Aug 31 10:12 adv06
-rwxr-xr-x   1 root     root        22804 Aug 31 10:12 adv07
-rwxr-xr-x   1 root     root        22813 Aug 31 10:12 adv08
-rwxr-xr-x   1 root     root        22595 Aug 31 10:12 adv09
-rwxr-xr-x   1 root     root        22467 Aug 31 10:12 adv10
-rwxr-xr-x   1 root     root        22627 Aug 31 10:12 adv11
-rwxr-xr-x   1 root     root        22706 Aug 31 10:12 adv12
-rwxr-xr-x   1 root     root        22468 Aug 31 10:12 adv13
-rwxr-xr-x   1 root     root        22886 Aug 31 10:12 adv14a
-rwxr-xr-x   1 root     root        22253 Aug 31 10:12 adv14b
-rwxr-xr-x   1 root     root        25950 Aug 31 10:12 advent
-rwxr-xr-x   1 root     root        18047 Aug 31 10:12 advint
-rwxr-xr-x   1 root     root        15442 Aug 31 10:12 arithmetic
-rwxr-xr-x   1 root     root        20246 Aug 31 10:12 backgammon
-rwxr-xr-x   1 root     root         9755 Aug 31 10:12 cowsay
-rwxr-xr-x   1 root     root        13757 Aug 31 10:12 fish
-rwxr-xr-x   1 root     root         2910 Aug 31 10:12 fortune
-rwxr-xr-x   1 root     root         9943 Aug 31 10:12 fortune-gen
-rw-r--r--   1 root     root       241378 Aug 31 10:12 fortune.dat
-rwxr-xr-x   1 root     root        15402 Aug 31 10:12 hamurabi
-rwxr-xr-x   1 root     root        26770 Aug 31 10:12 invaders
-rwxr-xr-x   1 root     root         8236 Aug 31 10:12 l9x
drwxr-xr-x   2 root     root          512 Aug 31 10:12 lib
-rwxr-xr-x   1 root     root         9544 Aug 31 10:12 moo
-rwxr-xr-x   1 root     root        21231 Aug 31 10:12 myst01
-rwxr-xr-x   1 root     root        21215 Aug 31 10:12 myst02
-rwxr-xr-x   1 root     root        21316 Aug 31 10:12 myst03
-rwxr-xr-x   1 root     root        22030 Aug 31 10:12 myst04
-rwxr-xr-x   1 root     root        22636 Aug 31 10:12 myst05
-rwxr-xr-x   1 root     root        21196 Aug 31 10:12 myst06
-rwxr-xr-x   1 root     root        20914 Aug 31 10:12 myst07
-rwxr-xr-x   1 root     root        23183 Aug 31 10:12 myst08
-rwxr-xr-x   1 root     root        22554 Aug 31 10:12 myst09
-rwxr-xr-x   1 root     root        21373 Aug 31 10:12 myst10
-rwxr-xr-x   1 root     root        22665 Aug 31 10:12 myst11
-rwxr-xr-x   1 root     root        15467 Aug 31 10:12 qrun
-rwxr-xr-x   1 root     root        33663 Aug 31 10:12 startrek
-rwxr-xr-x   1 root     root        16229 Aug 31 10:12 taylormade
-rwxr-xr-x   1 root     root        10137 Aug 31 10:12 ttt
-rwxr-xr-x   1 root     root        14620 Aug 31 10:12 wump
-rwxr-xr-x   1 root     root        18349 Aug 31 10:12 z1
-rwxr-xr-x   1 root     root        18366 Aug 31 10:12 z2
-rwxr-xr-x   1 root     root        18357 Aug 31 10:12 z3
-rwxr-xr-x   1 root     root        20549 Aug 31 10:12 z4
-rwxr-xr-x   1 root     root        23305 Aug 31 10:12 z5
-rwxr-xr-x   1 root     root        23311 Aug 31 10:12 z8

/usr/games/lib:
-rw-r--r--   1 root     root        46458 Aug 31 10:12 advent.db

/usr/include:
drwxr-xr-x   2 root     root          512 Aug 31 10:12 6303
drwxr-xr-x   2 root     root          512 Aug 31 10:12 6502
drwxr-xr-x   2 root     root          512 Aug 31 10:12 6800
drwxr-xr-x   2 root     root         1024 Aug 31 10:12 68000
drwxr-xr-x   2 root     root          512 Aug 31 10:12 6809
drwxr-xr-x   2 root     root          512 Aug 31 10:12 68hc11
drwxr-xr-x   2 root     root          512 Aug 31 10:12 8080
drwxr-xr-x   2 root     root          512 Aug 31 10:12 8085
drwxr-xr-x   2 root     root          512 Aug 31 10:12 8086
-rw-r--r--   1 root     root         1429 Aug 31 10:12 aes256.h
-rw-r--r--   1 root     root           46 Aug 31 10:12 alloc.h
-rw-r--r--   1 root     root          239 Aug 31 10:12 ar.h
drwxr-xr-x   2 root     root          512 Aug 31 10:12 armm4
drwxr-xr-x   2 root     root          512 Aug 31 10:12 arpa
-rw-r--r--   1 root     root          624 Aug 31 10:12 assert.h
-rw-r--r--   1 root     root          333 Aug 31 10:12 cpu_ioctl.h
-rw-r--r--   1 root     root          651 Aug 31 10:12 ctype.h
-rw-r--r--   1 root     root         8548 Aug 31 10:12 curses.h
-rw-r--r--   1 root     root         1850 Aug 31 10:12 dirent.h
-rw-r--r--   1 root     root          787 Aug 31 10:12 err.h
-rw-r--r--   1 root     root         3820 Aug 31 10:12 errno.h
drwxr-xr-x   2 root     root          512 Aug 31 10:12 esp8266
-rw-r--r--   1 root     root         1014 Aug 31 10:12 fcntl.h
-rw-r--r--   1 root     root          143 Aug 31 10:12 features.h
-rw-r--r--   1 root     root          864 Aug 31 10:12 fenv.h
-rw-r--r--   1 root     root          725 Aug 31 10:12 float.h
-rw-r--r--   1 root     root          110 Aug 31 10:12 ftw.h
-rw-r--r--   1 root     root          266 Aug 31 10:12 getopt.h
-rw-r--r--   1 root     root         1161 Aug 31 10:12 gpt.h
-rw-r--r--   1 root     root          722 Aug 31 10:12 grp.h
-rw-r--r--   1 root     root          114 Aug 31 10:12 libgen.h
-rw-r--r--   1 root     root          758 Aug 31 10:12 libintl.h
-rw-r--r--   1 root     root          913 Aug 31 10:12 limits.h
-rw-r--r--   1 root     root         1490 Aug 31 10:12 locale.h
-rw-r--r--   1 root     root          260 Aug 31 10:12 malloc.h
-rw-r--r--   1 root     root         8851 Aug 31 10:12 math.h
-rw-r--r--   1 root     root          551 Aug 31 10:12 mbr.h
-rw-r--r--   1 root     root           46 Aug 31 10:12 memory.h
-rw-r--r--   1 root     root          883 Aug 31 10:12 mntent.h
drwxr-xr-x   2 root     root          512 Aug 31 10:12 msp430x
-rw-r--r--   1 root     root           78 Aug 31 10:12 ncurses.h
drwxr-xr-x   2 root     root          512 Aug 31 10:12 net
drwxr-xr-x   2 root     root          512 Aug 31 10:12 netinet
drwxr-xr-x   2 root     root          512 Aug 31 10:12 ns32k
-rw-r--r--   1 root     root          625 Aug 31 10:12 paths.h
drwxr-xr-x   2 root     root          512 Aug 31 10:12 pdp11
-rw-r--r--   1 root     root          247 Aug 31 10:12 poll.h
-rw-r--r--   1 root     root         2942 Aug 31 10:12 proc.h
-rw-r--r--   1 root     root          817 Aug 31 10:12 pwd.h
drwxr-xr-x   2 root     root          512 Aug 31 10:12 readline
-rw-r--r--   1 root     root          720 Aug 31 10:12 regexp.h
-rw-r--r--   1 root     root          153 Aug 31 10:12 regmagic.h
drwxr-xr-x   2 root     root          512 Aug 31 10:12 riscv32
-rw-r--r--   1 root     root         1667 Aug 31 10:12 search.h
-rw-r--r--   1 root     root         3669 Aug 31 10:12 setjmp.h
-rw-r--r--   1 root     root         1635 Aug 31 10:12 signal.h
-rw-r--r--   1 root     root         5395 Aug 31 10:12 stdio.h
-rw-r--r--   1 root     root         3324 Aug 31 10:12 stdlib.h
-rw-r--r--   1 root     root         2747 Aug 31 10:12 string.h
-rw-r--r--   1 root     root           46 Aug 31 10:12 strings.h
drwxr-xr-x   2 root     root         1536 Aug 31 10:12 sys
-rw-r--r--   1 root     root         6252 Aug 31 10:12 syscalls.h
-rw-r--r--   1 root     root         5232 Aug 31 10:12 sysexits.h
-rw-r--r--   1 root     root          482 Aug 31 10:12 termcap.h
-rw-r--r--   1 root     root           48 Aug 31 10:12 termio.h
-rw-r--r--   1 root     root         4346 Aug 31 10:12 termios.h
-rw-r--r--   1 root     root         1828 Aug 31 10:12 time.h
drwxr-xr-x   2 root     root          512 Aug 31 10:12 tms9995
-rw-r--r--   1 root     root          139 Aug 31 10:12 types.h
-rw-r--r--   1 root     root         3741 Aug 31 10:12 unistd.h
-rw-r--r--   1 root     root          268 Aug 31 10:12 utime.h
-rw-r--r--   1 root     root         1165 Aug 31 10:12 utmp.h
-rw-r--r--   1 root     root          280 Aug 31 10:12 utsname.h
-rw-r--r--   1 root     root          272 Aug 31 10:12 varargs.h
-rw-r--r--   1 root     root           22 Aug 31 10:12 wait.h
drwxr-xr-x   2 root     root          512 Aug 31 10:12 wrx6

/usr/include/6303:
-rw-r--r--   1 root     root          413 Aug 31 10:12 stdarg.h
-rw-r--r--   1 root     root          108 Aug 31 10:12 stdbool.h
-rw-r--r--   1 root     root          253 Aug 31 10:12 stddef.h
-rw-r--r--   1 root     root          651 Aug 31 10:12 stdint.h

/usr/include/6502:
-rw-r--r--   1 root     root           60 Aug 31 10:12 conio.h
-rw-r--r--   1 root     root           60 Aug 31 10:12 dbg.h
-rw-r--r--   1 root     root           60 Aug 31 10:12 device.h
-rw-r--r--   1 root     root           60 Aug 31 10:12 dio.h
-rw-r--r--   1 root     root           60 Aug 31 10:12 serial.h
-rw-r--r--   1 root     root          535 Aug 31 10:12 stdint.h

/usr/include/6800:
-rw-r--r--   1 root     root          541 Aug 31 10:12 stdarg.h
-rw-r--r--   1 root     root          108 Aug 31 10:12 stdbool.h
-rw-r--r--   1 root     root          253 Aug 31 10:12 stddef.h
-rw-r--r--   1 root     root          535 Aug 31 10:12 stdint.h

/usr/include/68000:
-rw-r--r--   1 root     root         8667 Aug 31 10:12 float.h
-rw-r--r--   1 root     root         1272 Aug 31 10:12 iso646.h
-rw-r--r--   1 root     root         3701 Aug 31 10:12 limits.h
-rw-r--r--   1 root     root         9408 Aug 31 10:12 math-68881.h
-rw-r--r--   1 root     root         1210 Aug 31 10:12 stdalign.h
-rw-r--r--   1 root     root         4075 Aug 31 10:12 stdarg.h
-rw-r--r--   1 root     root         8869 Aug 31 10:12 stdatomic.h
-rw-r--r--   1 root     root         1524 Aug 31 10:12 stdbool.h
-rw-r--r--   1 root     root        13754 Aug 31 10:12 stddef.h
-rw-r--r--   1 root     root         6000 Aug 31 10:12 stdfix.h
-rw-r--r--   1 root     root         7029 Aug 31 10:12 stdint-gcc.h
-rw-r--r--   1 root     root           24 Aug 31 10:12 stdint.h
-rw-r--r--   1 root     root          330 Aug 31 10:12 syslimits.h
-rw-r--r--   1 root     root        10756 Aug 31 10:12 unwind.h
-rw-r--r--   1 root     root          139 Aug 31 10:12 varargs.h

/usr/include/6809:
-rw-r--r--   1 root     root          534 Aug 31 10:12 stdint.h
-rw-r--r--   1 root     root          322 Aug 31 10:12 sys.h

/usr/include/68hc11:
-rw-r--r--   1 root     root          253 Aug 31 10:12 stddef.h
-rw-r--r--   1 root     root          714 Aug 31 10:12 stdint.h

/usr/include/8080:
-rw-r--r--   1 root     root          541 Aug 31 10:12 stdarg.h
-rw-r--r--   1 root     root          108 Aug 31 10:12 stdbool.h
-rw-r--r--   1 root     root          153 Aug 31 10:12 stddef.h
-rw-r--r--   1 root     root         1111 Aug 31 10:12 stdint.h

/usr/include/8085:
-rw-r--r--   1 root     root          541 Aug 31 10:12 stdarg.h
-rw-r--r--   1 root     root          108 Aug 31 10:12 stdbool.h
-rw-r--r--   1 root     root          153 Aug 31 10:12 stddef.h
-rw-r--r--   1 root     root         1062 Aug 31 10:12 stdint.h

/usr/include/8086:
-rw-r--r--   1 root     root           24 Aug 31 10:12 stdint.h

/usr/include/armm4:
-rw-r--r--   1 root     root         7029 Aug 31 10:12 stdint.h

/usr/include/arpa:
-rw-r--r--   1 root     root         1188 Aug 31 10:12 inet.h

/usr/include/esp8266:
-rw-r--r--   1 root     root         7029 Aug 31 10:12 stdint-gcc.h
-rw-r--r--   1 root     root           24 Aug 31 10:12 stdint.h

/usr/include/msp430x:
-rw-r--r--   1 root     root          382 Aug 31 10:12 stdint.h

/usr/include/net:
-rw-r--r--   1 root     root         1848 Aug 31 10:12 if.h

/usr/include/netinet:
-rw-r--r--   1 root     root          788 Aug 31 10:12 in.h

/usr/include/ns32k:
-rw-r--r--   1 root     root         4075 Aug 31 10:12 stdarg.h
-rw-r--r--   1 root     root         1524 Aug 31 10:12 stdbool.h
-rw-r--r--   1 root     root        13483 Aug 31 10:12 stddef.h
-rw-r--r--   1 root     root          651 Aug 31 10:12 stdint.h

/usr/include/pdp11:
-rw-r--r--   1 root     root           24 Aug 31 10:12 stdint.h

/usr/include/readline:
-rw-r--r--   1 root     root          308 Aug 31 10:12 readline.h

/usr/include/riscv32:
-rw-r--r--   1 root     root         4075 Aug 31 10:12 stdarg.h
-rw-r--r--   1 root     root         1524 Aug 31 10:12 stdbool.h
-rw-r--r--   1 root     root        13483 Aug 31 10:12 stddef.h
-rw-r--r--   1 root     root          651 Aug 31 10:12 stdint.h

/usr/include/sys:
-rw-r--r--   1 root     root          342 Aug 31 10:12 cdefs.h
-rw-r--r--   1 root     root          149 Aug 31 10:12 compiler.h
-rw-r--r--   1 root     root          552 Aug 31 10:12 drivewire.h
-rw-r--r--   1 root     root           18 Aug 31 10:12 errno.h
-rw-r--r--   1 root     root           48 Aug 31 10:12 exec.h
-rw-r--r--   1 root     root          425 Aug 31 10:12 file.h
-rw-r--r--   1 root     root           93 Aug 31 10:12 fp.h
-rw-r--r--   1 root     root          604 Aug 31 10:12 gpio.h
-rw-r--r--   1 root     root         6603 Aug 31 10:12 graphics.h
-rw-r--r--   1 root     root         1259 Aug 31 10:12 input.h
-rw-r--r--   1 root     root           81 Aug 31 10:12 ioctl.h
-rw-r--r--   1 root     root          349 Aug 31 10:12 kd.h
-rw-r--r--   1 root     root          568 Aug 31 10:12 library.h
-rw-r--r--   1 root     root           76 Aug 31 10:12 lock.h
-rw-r--r--   1 root     root          100 Aug 31 10:12 mman.h
-rw-r--r--   1 root     root          263 Aug 31 10:12 mount.h
-rw-r--r--   1 root     root         1810 Aug 31 10:12 net_native.h
-rw-r--r--   1 root     root         4396 Aug 31 10:12 netdev.h
-rw-r--r--   1 root     root          333 Aug 31 10:12 param.h
-rw-r--r--   1 root     root          110 Aug 31 10:12 resource.h
-rw-r--r--   1 root     root          468 Aug 31 10:12 rtc.h
-rw-r--r--   1 root     root          291 Aug 31 10:12 seek.h
-rw-r--r--   1 root     root           20 Aug 31 10:12 signal.h
-rw-r--r--   1 root     root         1427 Aug 31 10:12 socket.h
-rw-r--r--   1 root     root         1726 Aug 31 10:12 stat.h
-rw-r--r--   1 root     root          231 Aug 31 10:12 statfs.h
-rw-r--r--   1 root     root          549 Aug 31 10:12 statvfs.h
-rw-r--r--   1 root     root         1949 Aug 31 10:12 super.h
-rw-r--r--   1 root     root           91 Aug 31 10:12 swap.h
-rw-r--r--   1 root     root         1594 Aug 31 10:12 time.h
-rw-r--r--   1 root     root          278 Aug 31 10:12 times.h
-rw-r--r--   1 root     root         1642 Aug 31 10:12 types.h
-rw-r--r--   1 root     root          611 Aug 31 10:12 userstructs.h
-rw-r--r--   1 root     root          258 Aug 31 10:12 utsname.h
-rw-r--r--   1 root     root         1668 Aug 31 10:12 wait.h

/usr/include/tms9995:
-rw-r--r--   1 root     root          425 Aug 31 10:12 stdarg.h
-rw-r--r--   1 root     root          109 Aug 31 10:12 stdbool.h
-rw-r--r--   1 root     root          253 Aug 31 10:12 stddef.h
-rw-r--r--   1 root     root          653 Aug 31 10:12 stdint.h

/usr/include/wrx6:
-rw-r--r--   1 root     root          413 Aug 31 10:12 stdarg.h
-rw-r--r--   1 root     root          108 Aug 31 10:12 stdbool.h
-rw-r--r--   1 root     root          253 Aug 31 10:12 stddef.h
-rw-r--r--   1 root     root          651 Aug 31 10:12 stdint.h

/usr/lib:
-rw-r--r--   1 root     root         1393 Aug 31 10:12 liberror.txt
-rwxr-xr-x   1 root     root        11683 Aug 31 10:12 tchelp
drwx--x--x   2 root     root          512 Aug 31 10:12 trek

/usr/lib/trek:
-rwxr-xr-x   1 root     root         4071 Aug 31 10:12 startrek.doc
-rwxr-xr-x   1 root     root          185 Aug 31 10:12 startrek.fatal
-rwxr-xr-x   1 root     root          309 Aug 31 10:12 startrek.intro
-rwxr-xr-x   1 root     root          226 Aug 31 10:12 startrek.logo

/usr/man:
drwxr-xr-x   2 root     root         1024 Aug 31 10:12 man1
drwxr-xr-x   2 root     root          512 Aug 31 10:12 man2
drwxr-xr-x   2 root     root          512 Aug 31 10:12 man3
drwxr-xr-x   2 root     root          512 Aug 31 10:12 man4
drwxr-xr-x   2 root     root          512 Aug 31 10:12 man5
drwxr-xr-x   2 root     root          512 Aug 31 10:12 man6
drwxr-xr-x   2 root     root          512 Aug 31 10:12 man7
drwxr-xr-x   2 root     root          512 Aug 31 10:12 man8

/usr/man/man1:
-rw-r--r--   1 root     root          745 Aug 31 10:12 comm.1
-rw-r-xr-x   1 root     root          378 Aug 31 10:12 cp.1
-rw-r-xr-x   1 root     root         1752 Aug 31 10:12 cpuinfo.1
-rw-r--r--   1 root     root         2409 Aug 31 10:12 crypt.1
-rw-r-xr-x   1 root     root          984 Aug 31 10:12 cu.1
-rw-r-xr-x   1 root     root          401 Aug 31 10:12 date.1
-rw-r--r--   1 root     root         4310 Aug 31 10:12 dc.1
-rw-r--r--   1 root     root         2455 Aug 31 10:12 diff.1
-rw-r--r--   1 root     root         1670 Aug 31 10:12 diff3.1
-rw-r--r--   1 root     root          645 Aug 31 10:12 dwdate.1
-rw-r--r--   1 root     root        19197 Aug 31 10:12 fsh.1
-rw-r--r--   1 root     root         1844 Aug 31 10:12 join.1
-rw-r-xr-x   1 root     root         2115 Aug 31 10:12 less.1
-rw-r--r--   1 root     root          686 Aug 31 10:12 look.1
-rw-r-xr-x   1 root     root         2606 Aug 31 10:12 man.1
-rw-r--r--   1 root     root          560 Aug 31 10:12 mesg.1
-rw-r-xr-x   1 root     root          538 Aug 31 10:12 mkdir.1
-rw-r-xr-x   1 root     root          486 Aug 31 10:12 mv.1
-rw-r--r--   1 root     root          732 Aug 31 10:12 newgrp.1
-rw-r-xr-x   1 root     root         1914 Aug 31 10:12 ps.1
-rw-r--r--   1 root     root         2465 Aug 31 10:12 ptx.1
-rw-r--r--   1 root     root          327 Aug 31 10:12 rev.1
-rw-r--r--   1 root     root        19197 Aug 31 10:12 sh.1
-rw-r-xr-x   1 root     root          371 Aug 31 10:12 size.1
-rw-r--r--   1 root     root          565 Aug 31 10:12 split.1
-rw-r-xr-x   1 root     root          686 Aug 31 10:12 substroot.1
-rw-r--r--   1 root     root          520 Aug 31 10:12 sum.1
-rw-r--r--   1 root     root          759 Aug 31 10:12 time.1
-rw-r--r--   1 root     root          777 Aug 31 10:12 tsort.1
-rw-r--r--   1 root     root          544 Aug 31 10:12 wall.1

/usr/man/man2:

/usr/man/man3:

/usr/man/man4:

/usr/man/man5:

/usr/man/man6:
-rw-r--r--   1 root     root         1708 Aug 31 10:12 arithmetic.6
-rw-r--r--   1 root     root          251 Aug 31 10:12 backgammon.6
-rw-r--r--   1 root     root          814 Aug 31 10:12 wump.6

/usr/man/man7:

/usr/man/man8:
-rw-r--r--   1 root     root         1331 Aug 31 10:12 cron.8
-rw-r--r--   1 root     root         1517 Aug 31 10:12 makekey.8

/usr/share:

/usr/src:
drwxr-xr-x   2 root     root          512 Aug 31 10:12 fforth

/usr/src/fforth:
-rw-r--r--   1 root     root        27363 Aug 31 10:12 fforth_tests.fth

/var:
drwxr-xr-x   2 root     root          512 Aug 31 10:12 mail
drwxr-xr-x   2 root     root          512 Aug 31 10:17 run
drwxr-xr-x   2 root     root          512 Aug 31 10:12 spool

/var/mail:

/var/run:
-rw-r--r--   1 root     root           50 Aug 31 10:17 utmp

/var/spool:
# 
```
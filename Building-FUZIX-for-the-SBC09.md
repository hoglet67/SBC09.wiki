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
# Filesystem content
```
# ls -R /
/:
bin
dev
etc
init
mnt
root
tmp
usr
var

/bin:
banner
basename
bd
cal
cat
chgrp
chmem
chmod
chown
cksum
cmp
cp
cut
date
dd
decomp16
df
dirname
dosread
du
echo
ed
env
factor
false
fdisk
fgrep
flashrom
free
fsck
fsck-fuzix
fsh
gptparse
grep
groups
halt
head
id
kbdrate
kill
killall
ll
ln
logname
ls
man
mkdir
mkfifo
mkfs
mknod
mode
more
mount
mv
nvtool
od
pagesize
passwd
printenv
prtroot
ps
pwd
reboot
remount
rm
rmdir
sed
seq
setboot
setdate
sh
shutdown
sleep
sort
ssh
stty
su
substroot
sum
swapon
sync
tail
tar
tee
telinit
termcap
tget
touch
tr
true
ue
umount
uname
uniq
uptime
uud
uue
vi
vile
wc
which
who
whoami
write
xargs
yes

/dev:
dw0
fd0
fd1
fd2
fd3
gpio
hda
hda1
hda10
hda11
hda12
hda13
hda14
hda15
hda2
hda3
hda4
hda5
hda6
hda7
hda8
hda9
hdb
hdb1
hdb10
hdb11
hdb12
hdb13
hdb14
hdb15
hdb2
hdb3
hdb4
hdb5
hdb6
hdb7
hdb8
hdb9
hdc
hdc1
hdc10
hdc11
hdc12
hdc13
hdc14
hdc15
hdc2
hdc3
hdc4
hdc5
hdc6
hdc7
hdc8
hdc9
hdd
hdd1
hdd10
hdd11
hdd12
hdd13
hdd14
hdd15
hdd2
hdd3
hdd4
hdd5
hdd6
hdd7
hdd8
hdd9
i2c
input
kmem
mem
net
null
proc
rd0
rd1
rtc
sys
tty
tty1
tty2
tty3
tty4
tty5
tty6
tty7
tty8
zero

/etc:
fstab
group
inittab
issue
motd
mtab
netrc
passwd
rc
rc.halt
resolv.conf
termcap

/mnt:

/root:

/tmp:

/usr:
bin
doc
games
include
lib
man
share
src

/usr/bin:
[
ac
accton
almanac
as09
at
atrun
calendar
clear
col
comm
cron
crypt
dc
deroff
diff
diff3
diffh
dig
echoping
expr
fforth
find
htget
httpd
ifconfig
join
ld09
look
m4
make
makekey
mesg
netd-coconic
netd-lwwire
newgrp
ntpdate
pg
ping
pr
ptx
rev
scc6801
scc6809
scc8080
sccz80
split
sum
telnet
test
time
tinyirc
tsort
units
wall

/usr/doc:

/usr/games:
adv01
adv02
adv03
adv04
adv05
adv06
adv07
adv08
adv09
adv10
adv11
adv12
adv13
adv14a
adv14b
advent
advint
arithmetic
backgammon
cowsay
fish
fortune
fortune-gen
fortune.dat
hamurabi
invaders
lib
moo
myst01
myst02
myst03
myst04
myst05
myst06
myst07
myst08
myst09
myst10
myst11
qrun
startrek
taylormade
ttt
wump
z1
z2
z3
z4
z5
z8

/usr/games/lib:
advent.db

/usr/include:

/usr/lib:
liberror.txt
tchelp
trek

/usr/lib/trek:
startrek.doc
startrek.fatal
startrek.intro
startrek.logo

/usr/man:
man1
man2
man3
man4
man5
man6
man7
man8

/usr/man/man1:
comm.1
crypt.1
dc.1
diff.1
diff3.1
fsh.1
join.1
look.1
man.1
mesg.1
newgrp.1
ptx.1
rev.1
sh.1
split.1
sum.1
time.1
tsort.1
wall.1

/usr/man/man2:

/usr/man/man3:

/usr/man/man4:

/usr/man/man5:

/usr/man/man6:
arithmetic.6
backgammon.6
wump.6

/usr/man/man7:

/usr/man/man8:
cron.8
makekey.8

/usr/share:

/usr/src:
fforth

/usr/src/fforth:
fforth_tests.fth

/var:
mail
run
spool

/var/mail:

/var/run:
initctl
utmp

/var/spool:
```
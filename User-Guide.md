# Quick Start

The quickest way to get started with SBC09 is using a Laptop + 6-pin USB UART connected to Serial Port A. As well as acting as a serial console, this can be used to provide power.

The initial jumper setup depends on whether you are using a 6x09 (none "E") or a 6x09E ("E") CPU. (the E marking indicates the CPU needs an external quadrature clock)

If you have a "none E" CPU then fit ONLY the following jumpers:
* JP4 (connected to the IRQ side)
* JP5/6/8 (this configures the board for a 6x09 CPU)
* JP11 (this powers the board from Serial Port A)

If you have a "E" CPU then fit ONLY the following jumpers:
* JP4 (connected to the IRQ side)
* JP7 (this configures the board for a 6x09E CPU)
* JP11 (this powers the board from Serial Port A)

The default firmware image contains two different operating systems:
- Mini MOS / BBC BASIC
- FUZIX

The serial port settings are different for:
- Mini MOS / BBC Basic: 115,200 baud, 8 bits, no parity, RTS/CTS flow control
- FUZIX: 9,600 baud, 8 bits, no parity, no flow control

By default the system will boot into Mini MOS / BBC BASIC

To boot into FUZIX:
- fit JP3
- connect a micro SD card interface to the 6-pin SD card connector (J4)
- install a micro SD card containing the FUZIX file system image

# Schematics

The latest schematic can be found here:
https://github.com/hoglet67/SBC09/blob/two_pals/kicad/sbc09.pdf

# Jumper Reference

## Firmware configuration:

* JP1 - if fitted the firmware will enable the MMU
* JP2 - if fitted the firmware will use an 8KB block size (rather a 16KB block size)
* JP3 - if fitted the firmware will boot FUZIX (rather than Mini MOS/BBC BASIC)

Mini MOS/BBC BASIC will work with any MMU configuration
- MMU disabled
- MMU enabled, 8K Block Size
- MMU enabled, 16K block Size

At present there is no support in BBC BASIC for using the paged memory. But the adventureous user could write some BBC BASIC that interacted with the MMU registers directly.

FUZIX is currently hard coded to enable the MMU with a 16KB block size. Jumpers JP1/2 are ignored.

## UART interrupt:

* JP4 - connects the UART interrupt output to either the 6x09 IRQ input or the 6x09 FIRQ input

Note: The current MiniMOS UART driver expects IRQ to be used.

## CPU Type Selection:

Jumpers JP5/6/7/8 are used to select between a 6x09 and an 6x09E CPU:
* JP5 - fit if a 6x09 CPU is present 
* JP6 - fit if a 6x09 CPU is present
* JP7 - fit if a 6x09E CPU is present
* JP8 - fit if a 6x09 CPU is present

Note: It's IMPORTANT to set these links correctly or the hardware may be damaged

## FLASH ROM Write Enable

* JP9 - fit to allow the FLASH ROM to be written

## Power Supply Options:

* JP10 - fit ONLY if the board is being powered from the 50-pin expansion bus connector
* JP11 - fit ONLY if the board is being powered from the 6-pin Serial Port A connector

SBC09 Mini can be powered in three ways:
- from the 4-pin MOLEX power connector
- from the 50-pin expansion bus, if JP10 is fitted
- from the 6-pin serial port A, if JP11 is fitted

Note: Make sure power is supplied from just one of these sources.

# Link Reference

## Firmware configuration:

* JP1 - if fitted the firmware will to enable the MMU
* JP2 - if fitted the firmware will use an 8KB block size (rather a 16KB block size)
* JP3 - if fitted the firmware will boot FUZIX (rather than Mini MOS/BBC BASIC)

Mini MOS/BBC BASIC will boot with any MMU configuration
- MMU disabled
- MMU enabled, 8K Block Size
- MMU enabled, 16K block Size

At present there is no support in BBC BASIC for using the paged memory. But the adventureous user could write some BBC Basic that interacted with the MMU registers directly.

FUZIX is currently hard coded to enable the MMU with a 16KB block size. Jumpers JP1/2 are ignored.

## UART interrupt:

* JP4 - connect the UART interrupt output to either the 6x09 IRQ input or the 6x09 FIRQ input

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

* JP10 - fit ONLY if the board is being powered from the 6-pin Serial Port A connector
* JP11 - fit ONLY if the board is being powered from the 50-pin expansion bus connector

SBC09 Mini can be powered in three ways:
- from the 4-pin MOLEX power connector
- from the 50-pin expansion bus, if JP10 is fitted
- from the 6-pin serial port A, if JP11 is fitted

Note: It's IMPORTANT to set these links correctly or the hardware may be damaged. Make sure power is supplied from just one of these sources.



# Overview

These instructions are for physically installing and connecting a Raspberry Pi (RPi) Zero 2 W to a NABU computer by using a custom daughterboard. The daughterboard is placed between the NABU motherboard and the TR1863 UART IC. This taps into the NABU TTL data signals that would be converted to RS422 and instead converts the signals to USB.

The project is based on two items designed by others. The daughterboard is designed by Kris Sekula of [My Geeky Hobby](https://mygeekyhobby.com/). The PCB can be purchased from PCWWay. The mount to attach the RPi to the expansion port of the NABU is designed by Will Bright and the 3D print STL file is available for free at Thingiverse. The links for both are in the BOM.

This build method allows for a completely self-contained NABU and RetroNET Internet Adapter.

# Bill of Materials

Links are provided for reference. Feel free to purchase from wherever you see fit. 

| Item | Quantity | Notes/URLs
|---|---|---|
|Raspberry Pi Zero 2 W|1|A Zero 2 W is required because the RetroNET Internet Adapter requires ARM CPU version 8 or higher.|
|Micro SD card|1|8 GB minimum. An SD card which does not pass the RPi SD card test will work fine, but booting will take longer.|
|TTL to USB adapter daughterboard|1|https://www.pcbway.com/project/shareproject/NABU_native_USB_to_serial_adapter_4c1e523b.html
|TTL to USB converter|1|https://www.banggood.com/Geekcreit-FT232RL-FTDI-USB-To-TTL-Serial-Converter-Adapter-Module-Geekcreit-for-Arduinno-products-that-work-with-official-Arduinno-boards-p-1986031.html|
|RPi Zero 2 W expansion port internal mount|1|https://www.thingiverse.com/thing:6710681|
|40 pin DIP 2.54mm pitch IC socket|1|A low cost socket is OK if not intending on re-seating the TR1863 IC multiple times.|
|Gold plated 2.54mm male 40 pin single row straight round pin header strip|2|Use quality machined pin headers for this part. https://www.ebay.com/itm/171830872054|
|9 pin 2.54mm male pin header|2|Make the 9 pin headers from a larger unit. https://www.ebay.com/itm/192706747569|
|8"-10" length of twisted pair 28 gauge solid wire|1 pair|Obtain from a solid conductor Ethernet cable. Do not use a longer run than 10".
|10"-12" Micro USB male to Mini USB male data cable|1|https://www.ebay.com/itm/125789732124|
|Tiny tiny screws|2|Used to secure the RPi to the 3D printed internal mount. Screws should be self-tapping.


# Assembly

The daughterboard and internal mount are two separate assemblies.

## Daughterboard

Build the daughterboard from the following items in the BOM:

* TTL to USB adapter daughterboard
* TTL to USB converter
* 40 pin DIP 2.54mm pitch IC socket
* (2) Gold plated 2.54mm male 40 pin single row straight round pin header strips
* (2) 9 pin 2.54mm male pin headers

In these instructions, the top and bottom of the daughterboard are defined as:
| Top of daughterboard | Bottom of daughterboard |
|---|---|
|<img src="https://github.com/christopher-petzel/niam/blob/main/images/d_top.jpg" width="400">|<img src="https://github.com/christopher-petzel/niam/blob/main/images/d_bottom.jpg" width="400">|

Mount each item in the following order:
1. Solder the 2 gold plated 40 row pin headers to the bottom on the daughterboard. Use 40 pin socket or a breadboard to align the pins at a perfect 90 degree angle from the PCB.
   1. <a href="https://github.com/christopher-petzel/niam/blob/main/images/g40p.jpg" target="_blank"><img src="https://github.com/christopher-petzel/niam/blob/main/images/g40p.jpg" width="400"></a>
1. Trim the 20 pin headers on the inside of the top side of the PCB. This is needed so the IC socket will mount correctly. The row to trim is circled in red in the image below.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/trim.jpg" width="400">


## Internal Mount

# Installation
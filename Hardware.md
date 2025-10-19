# Overview

These instructions are for physically installing and connecting a Raspberry Pi (RPi) Zero 2 W to a NABU computer by using a custom daughterboard. The daughterboard is placed between the NABU motherboard and the TR1863 UART IC. This taps into the NABU TTL data signals that would otherwise be converted to RS422, and instead converts the signals to USB.

<img src="https://github.com/christopher-petzel/niam/blob/main/images/final.jpg">

The project is based on two items designed by others. The daughterboard is designed by Kris Sekula of [My Geeky Hobby](https://mygeekyhobby.com/). The daughterboard PCB can be purchased from PCWWay. The mount to attach the RPi to the expansion port of the NABU is designed by Will Bright and his 3D print STL file is available for free at Thingiverse. The links for both are in the BOM.

This build method allows for a completely self-contained NABU and RetroNET Internet Adapter.

Right click on any image and select "Open Image in New Tab" to see the high resolution full size image.

# Knowledge Prerequisites

* Intermediate soldering skills are necessary to build the daughterboard. This is because of the large number of close pin headers which need to be soldered.
* Basic electronic repair skills will be helpful. For example, you should know that when working on electronics, the power should be turned off, if not disconnected completely.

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

Assemble each item in the following order:
1. Mount the 2 gold plated 40 row pin headers to the bottom of the daughterboard. Use the 40 pin socket or a breadboard to align the pins at a perfect 90 degree angle from the PCB, then solder them in place.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/g40p.jpg" width="400">
1. Trim the 20 pin headers on the inside of the top side of the PCB. This is needed so the IC socket will mount correctly. The row to trim is circled in red in the image below.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/trim.jpg" width="400">
1. Dry fit the 40 pin DIP IC socket to the top of the PCB. Use paper or some other thin object to align the socket parallel with the PCB before soldering. The socket will not sit flat on the outer side of the PCB because of the inside row of pin headers that were previously trimmed. There will be a gap between the PCB and this side of the socket, as seen circled in red in the image below.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/gap.jpg" width="400">
1. Solder the IC socket in place once it is aligned and secured.
1. Mount the (2) 9 pin header rows to the top of the PCB. Use the TTL to USB converter to align the pins at a perfect 90 degree angle from the PCB.
1. Solder the (2) 9 pin header rows in place. Trim the excess pin length from the soldered side of the headers.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/9pin.jpg" width="400">
1. Mount the TTL to USB converter on the top of the PCB, to the (2) rows of 9 pin headers. Orient the TTL to USB converter so that the USB connector is flush with the edge of the PCB, as shown on the PCB silkscreen and in the image below.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/ttlusbor.jpg" width="400">
1. Solder the TTL to USB converter in place. Trim the excess pin length from the pin headers.
1. Confirm that the jumper on the TTL to USB converter is set on 5V.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/5v.jpg" width="400">

There is a position for a clock crystal on the PCB. This build does not use a clock crystal because the baud rate is set for not using a clock crystal in the Internet Adapter configuration instructions.

The daughterboard build is finished.

## Internal Mount

Build the internal RPi mount from the following items in the BOM:

* Raspberry Pi Zero 2 W
* Micro SD card
* RPi Zero 2 W expansion port internal mount
* 8"-10" length of twisted pair 28 gauge solid wire
* Tiny tiny screws

Assemble each item in the following order:
1. Solder the two 8"-10" lengths of twisted pair 28 gauge solid wire so that the wires protrude from the top of the RPi. If a twisted pair of wires from an Ethernet cable are used, then one wire will be a solid color and the other wire will be striped with that same solid color and white. Use the solid color wire for the +5 volt (+5v) connection and use the striped color wire for the ground (GND) connection.
   1. Both +5v and GND have multiple pin pads which can be used. +5v can be connected to pin pad 2 or pin pad 4. There are many GND pads but for simplicity, connect GND to pin pad 6 or 14. The images below show the location, orientation and pin numbers of the pin pads.
      1. <img src="https://www.etechnophiles.com/wp-content/uploads/2021/11/Raspberry-Pi-Zero-2W-GPIO-Pinout.jpg" width="596">
      1. <img src="https://www.etechnophiles.com/wp-content/uploads/2023/05/GPIO-Pinout-Diagram.jpg" width="574">
1. Trim any extra wire from the bottom of the pin pads so that the RPi will fit into the mount.
1. Place the RPi on the RPi Zero 2 W expansion port internal mount. There is a slot on the internal side of the external wall of the mount in which the RPi will fit.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/slot.jpg" width="400">
1. Align the other end of the RPi over the screw indention on the 3D printed mount and use the 2 tiny tiny screws to affix the RPi to the mount.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/tinytiny.jpg" width="400">

The internal mount build is finished.

# Installation

There are 3 main operations for installation.

## Daughterboard

1. Carefully remove the TR1863 UART IC from its socket. Pay attention to the location of the orientation mark on the IC, you will need to know that orientation later. Because of the nearby location of other components, it may not be possible to remove the IC with a chip pulling tool. However it is removed, be careful to not bend any pins or damage the socket.
1. Carefully mount the finished daughterboard into the UART socket. Pay particular attention to the pin angles on the daughterboard as they will only align as perfectly as they were soldered into place. The daughterboard will mount in the orientation shown in this image (the TR1863 UART IC is shown in this image but won't be installed on your daughterboard yet).
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/orientation.jpg" width="600">
1. Carefully mount the TR1863 UART IC onto the daughterboard as shown in the above image. Pay particular attention to the orientation mark on the IC when you install it. It will be in the same location as the above image.

## Internal Mount

1. The internal mount will be located in the second expansion bay from the left, as shown in the image below.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/panel.jpg" width="600">
1. Remove the metal plate and screws from the expansion bay. Keep the screws nearby, they will be used in the next step.
1. Using the screws, affix the internal mount to the inside of the NABU, keeping the entire unit inside the case.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/internal.jpg" width="600">
1. Solder the 2 8"-10" lengths of twisted pair 28 gauge solid wire that are connected to the RPi, to the +5v and GND rails on the NABU motherboard. There are vias on the motherboard where these wires can be soldered from the top of the PCB, without needing to remove the motherboard. The solid color wire will connect to the +5v rail, which is the narrower trace on the PCB and the striped color wire will connect to the GND rail, which is the wider trace on the PCB, as seen in the image below.
   1. <img src="https://github.com/christopher-petzel/niam/blob/main/images/rails.jpg" width="600">

## Connection

1. Using the 10"-12" Micro USB male to Mini USB male data cable, connect the TTL to USB adapter to the RPi USB port.
2. Insert the Micro SD card into the RPi through the port in the internal mount.

# Review

Review all work before applying power to the NABU.

When the NABU is powered on or powered off, the RPi will also be powered on or powered off.

# Completion

The hardware build for the NIAM is complete. Save yourself some time and do not yet install the cover on the NABU. You will need the cover off to begin the software installation, so that you can connect a keyboard and monitor to the RPi.

Install the OS and RetroNET Internet Adapter software using the [[Software]] instructions. 
# Overview

These instructions assume that the Raspberry Pi (RPi) Zero 2 W has been physically installed and connected to the NABU using the [[Hardware]] instructions. There are other ways to connect the RPi to the NABU. As long as the RPi is connected to the NABU correctly using the USB port of the RPi, these software instructions can be followed successfully.

A Raspberry Pi Zero cannot be used because the RetroNET Internet Adapter requires ARM CPU version 8 or higher.

These instructions are confirmed to work with specific versions of the Raspberry Pi OS and RetroNET Internet Adapter. Be sure to use the exact versions of software for best results.

# Knowledge Prerequisites

* A basic understanding of installing and using a Raspberry Pi is required. 
* Know how to use the text editor Nano. The instructions assume you are using Nano, but any Linux text editor can be used.
* Choose a password to be used with the username nabuia.
* Know the exact spelling of the Wifi which the RPi will connect to. The SSID will be typed and not selected from a list.
* Know the password for the Wifi which the RPi will connect to.

# Useful Information

The instructions are written for configuring a Raspberry Pi Zero 2 W with an attached keyboard and monitor. The RPi will connect to Wifi using using DHCP. It may be helpful, but not necessary, to use a static IP or assign the same IP every time via DHCP. Doing so is beyond the scope of these instructions.

It is not required to connect to the RPi via SSH for the basic setup. However, using SSH will make setup much easier, so that you can copy-paste configuration data. How to connect to a Pi using SSH is outside the scope of these instructions but the initial configuration of the Pi enables SSH, and the instructions will have you identify the current IP of the Pi at the appropriate time.

These instructions are written to configure Raspberry Pi OS using the raspi-config tool. The Raspberry Pi Imager software’s Advanced Settings allow pre-configuration of some items however the Imager creates an encrypted Wifi password, which is not compatible with some Wifi access points. If using the Imager to write the Raspberry Pi OS image to SD card, do not attempt to pre-configure the OS. Follow these instructions instead.

These instructions are based on Raspberry Pi OS Lite (32-bit) Debian Bookworm, release date 2024-03-15 and NABU RetroNet’s Internet Adapter release 2024.05.18.00. The Internet Adapter software is in rapid development at the time of this writing. Some things may change in future releases and may not be reflected in these instructions.

These instructions assume that all Pi commands are executed from the <code>nabuia</code> user’s home directory. This is where the user lands upon login, so as long as the working directory is not changed, there is no need to consider any additional path information in these
instructions.

A USB hub is not required or recommended. The instructions are written so that the keyboard and RS422 to USB converter are not connected at the same time. If a USB hub is used, the device path of the RS422 to USB converter will not be /dev/ttyUSB0 and will change depending on what devices are connected via USB. You have been warned.

When everything is setup and running, expect the time to boot after powering on to be about 35 seconds. When the RPi and NABU are given power at the same time, expect to see an <code>ADAPTER FAILURE</code> message on the NABU during the initial boot process. Once <code>PLEASE WAIT</code> is displayed on the NABU, the NABU has connected to the Internet Adapter on the Pi and will begin loading the RetroNET menu.

# Raspberry Pi OS Installation and Configuration

1. Use the utility of your choice to burn the Raspberry Pi OS image to an 8 GB or larger micro SD card.

Connect a keyboard and monitor to your Raspberry Pi Zero 2 W
1. and boot the Pi with the micro SD card.
1. 3. Once the system boots to the configuration utility, enter the
1. following data:
1. • Keyboard layout: If you are in the US, select Other then
1. English (US). This changes the list to US keyboards. Use the
1. same procedure to list keyboards in your country if not in the
1. US.
1. • Back at the Keyboard layout list, select English (US) at the
1. top of the list, then press Enter.
1. 4. Please enter new username: Type nabuia then press Enter.
1. 5. Please set a password for nabuia: Type a password you would
1. like to use, then press Enter.
1. 6. Please confirm the password: Type the same password again, then
1. press Enter.
1. 7. At the login prompt, login using the username nabuia and the
1. just created password.
1. 8. Begin the OS configuration by typing sudo raspi-config
1. and press Enter. You will now see the Raspberry Pi Software
1. Configuration Tool menu.
1. 9. Select option 1 System Options and press Enter.
1. • In the next menu, select option S1 Wireless LAN and press
1. Enter.
1. • Select the country in which the Pi is to be used Select your
1. country from the list then press Enter.
1. • You will see Wireless LAN country set to {your country two
1. letter code}. Press Enter.
1. • Please enter SSID Enter the SSID of your Wifi network and
1. press Enter.
1. • Please enter passphrase. Leave it empty if none. Enter your
1. 4/24/25, 21:04Blog – Petzel
1. 6 of 51
1. https://web.archive.org/web/20241207125935/https://pe...
1. Wifi network passphrase and press Enter.
1. 10. Back at the main menu, select option 1 System Options and press
1. Enter.
1. 11. In the next menu, select option S4 Hostname and press Enter.
1. • An instructional note will display. Press Enter.
1. • Please enter a hostname Remove the pre-populated
1. hostname. Type nabuia and press Enter.
1. 12. Back at the main menu, select option 3 Interface Options and
1. press Enter.
1. 13. In the next menu, select option I1 SSH and press Enter.
1. • Would you like the SSH server to be enabled? Press Tab until
1. <Yes> is selected then press Enter.
1. • Your SSH server is enabled Press Enter.
1. 14. Back at the main menu, select option 5 Localization Options and
1. press Enter.
1. 15. In the next menu, select option L2 Timezone and press Enter.
1. • Geographic area: Select your primary geographic area and
1. press Enter.
1. ◦ For US, select US and not Americas.
1. • Time zone: Select your timezone and press Enter.
1. 16. Back at the main menu, press Tab until is <Finish> is selected,
1. then press Enter.
1. 17. Would you like to reboot now? Press Enter to reboot.
1. 18. When prompted, log into the Pi.
1. 4/24/25, 21:04Blog – Petzel
1. 7 of 51
1. https://web.archive.org/web/20241207125935/https://pe...
1. 19. Obtain the current Pi IP address and make a note of it.
1. • Type ip a and press Enter.
1. • Find the inet value under the wlan0 heading.
1. • The IP is the address between inet and /
1. 20. From this point forward, it is possible to finish the configuration
1. by using SSH to connect to the Pi but it is not necessary. How to
1. connect to the Pi via SSH is beyond the scope of this document.
1. 21. Apply all updates using these two commands:
1. • If you have never had problems updating a Pi:
1. ◦ Type sudo apt update and press Enter.
1. ◦ Type sudo apt -y dist-upgrade and press Enter.
1. • Alternatively, if you have previously had problems with the
1. hostname archive.raspberrypi.com resolving to an IPv6
1. address when you do not use IPv6, or have had update
1. problems when updating a clean Pi build and don’t know
1. why:
1. ◦ Type sudo apt -o Acquire::ForceIPv4=true
1. update and press Enter.
1. ◦ Type sudo apt -o Acquire::ForceIPv4=true
1. -y dist-upgrade and press Enter.
1. • Updates can take a long time and appear to stop. Don’t panic,
1. just wait. Writing to SD card can be slow. Writing to a slow
1. SD card can be brutally slow.

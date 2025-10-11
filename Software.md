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
1. Connect a keyboard and monitor to your Raspberry Pi Zero 2 W and boot the Pi with the micro SD card.
1. Once the system boots to the configuration utility, enter the following data:
1. <code>Keyboard layout</code>: If you are in the US, select <code>Other</code> then select <code>English (US)</code>. This changes the list to US keyboards. Use the same procedure to list keyboards in your country if not in the US.
1. Back at the Keyboard layout list, select <code>English (US)</code> at the top of the list, then press Enter.
1. <code>Please enter new username</code>: Type <code>nabuia</code> then press Enter.
1. <code>Please set a password for nabuia</code>: Type a password you would like to use, then press Enter.
1. <code>Please confirm the password</code>: Type the same password again, then press Enter.
1. At the login prompt, login using the username <code>nabuia</code> and the just created password.
1. Begin the OS configuration by typing <code>sudo raspi-config</code >and press Enter. You will now see the Raspberry Pi Software Configuration Tool menu.
1. Select option <code>1 System Options</code> and press Enter.
   1. In the next menu, select option <code>S1 Wireless LAN</code> and press Enter.
   1. Select the country in which the RPi is to be used from <code>Select your country from the list</code> then press Enter.
   1. You will see <code>Wireless LAN country set to [your country two letter code]</code>. Press Enter.
   1. <code>Please enter SSID</code>: Enter the SSID of your Wifi network and press Enter.
   1. <code>Please enter passphrase, leave it empty if none</code>: Enter your Wifi network passphrase and press Enter.
1. Back at the main menu, select option <code>1 System Options</code> and press Enter.
1. In the next menu, select option <code>S4 Hostname</code> and press Enter.
   1. An instructional note will display. Press Enter.
   1. <code>Please enter a hostname</code>: Remove the pre-populated hostname. Type <code>nabuia</code> and press Enter.
1. Back at the main menu, select option <code>3 Interface Options</code> and press Enter.
1. In the next menu, select option <code>I1 SSH</code> and press Enter.
   1. <code>Would you like the SSH server to be enabled?</code>: Press Tab until <code>Yes</code> is selected then press Enter.
   1. <code>Your SSH server is enabled</code>: Press Enter.
1. Back at the main menu, select option <code>5 Localization Options</code> and press Enter.
1. In the next menu, select option <code>L2 Timezone</code> and press Enter.
   1. <code>Geographic area</code>: Select your primary geographic area and press Enter.
      1.For US, select <code>US</code> and not <code>Americas</code>.
   1. <code>Time zone</code>: Select your timezone and press Enter.
1. Back at the main menu, press Tab until is <code>Finish</code> is selected, then press Enter.
1. <code>Would you like to reboot now?</code> Press Enter to reboot.
1. When prompted, log into the RPi.
1. Obtain the current RPi IP address and make a note of it.
   1. Type <code>ip a</code> and press Enter.
   1. Find the <code>inet</code> value under the <code>wlan0</code> heading.
   1. The IP is the address between <code>inet</code> and <code>/</code>
1. From this point forward, it is possible to finish the configuration by using SSH to connect to the RPi, but it is not necessary. How to connect to the RPi via SSH is beyond the scope of this document.
1. Apply all updates using these two commands:
   1. If you have never had problems updating a Pi:
      1. Type <code>sudo apt update</code> and press Enter.
      1. Type <code>sudo apt -y dist-upgrade</code> and press Enter.
   1. Alternatively, if you have previously had problems with the hostname <code>archive.raspberrypi.com</code> resolving to an IPv6 address when you do not use IPv6, or have had update problems when updating a clean RPi build and don’t know why:
      1. Type <code>sudo apt -o Acquire::ForceIPv4=true update</code> and press Enter.
      1. Type <code>sudo apt -o Acquire::ForceIPv4=true -y dist-upgrade</code> and press Enter.
      1. Type <code>sudo apt update</code> and press Enter.
      1. Type <code>sudo apt -y dist-upgrade</code> and press Enter.
   1. Updates can take a long time and appear to stop. Don’t panic, just wait. Writing to SD card can be slow. Writing to a slow SD card can be brutally slow.

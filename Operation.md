There are a few operating procedures that will increase the enjoyment of the NIAM.

# Proper NABU and Pi Shutdown Procedure

It is recommended to properly shutdown the Raspberry Pi (RPi) and to not simply cut power from it. Generally, powering it off without a proper shutdown won’t be a problem but there is a slight chance it can corrupt data on
the SD card. This is the proper procedure for a safe shutdown of the RPi.
1. SSH into the RPi.
1. Type <code>sudo shutdown now</code> and press Enter.
1. Observe the green activity LED on the RPi and wait 10 seconds after it turns off before continuing.
   1. If you can’t see the green activity LED, wait at least 30 seconds after issuing the shutdown command before continuing.
1. Power off the RPi, if it is not being powered by the NABU.
1. Power off the NABU.

The NABU can be powered off at any time unless it is providing power to the RPi. Best practice will be to power off the NABU once the RPi has finished powering down.

# Add An Additional Wifi Connection

When moving the NABU to a new location, it is handy to add that location’s Wifi to the RPi for use by the Internet Adapter (IA). Since the primary instructions include downloading “all things,” it’s not necessary to connect the RPi and Internet Adapter to Wifi all the time, but it will be necessary to use Internet-dependent applications like chat.

This method allows adding a Wifi configuration to the the RPi without connecting a monitor and keyboard. This is done by editing the necessary files directly on the SD card with another computer, however, the other computer must be a Linux system so that it can edit the ext4 filesystem on the RPi's SD card. 

Windows System for Linux (WSL) can be used however using that is outside the scope of these instructions. Microsoft has a guide for mounting partitions in WSL at https://learn.microsoft.com/en-us/windows/wsl/wsl2-mount-disk. Good luck.

Short of using WSL, it is possible to temporarily boot your computer into Linux using a "live" Linux OS. Doing this is outside the scope of these instructions.

This text editing method is very simple if you can access the partition of the SD card named <code>rootfs</code> using another computer. Once you mount the rootfs partition of the SD card, navigate to it using the terminal. The file must be copied and edited as root. If you know how to do this with a GUI, you can use that option, however, the instructions are written for use in a terminal.

These instructions are for an advanced user, so they won’t tell you to
when to type and to press Enter.
1. Determine where the SD card is mounted in the filesystem.
   1. For example, I would find the SD card (and therefore the rootfs partition), in <code>/media/christopher/rootfs</code>. My Linux distribution auto-mounts partitions in <code>/media</code>, my username is <code>christopher</code>, and the partition name is <code>rootfs</code>.
1. For these instructions, I will be using [mount path] to define the path to rootfs. Replace [mount path] with your mount path to </code>/rootfs</code>.
1. Change the working directory to the location where Wifi configurations are stored.
   1. <code>cd /[mount path]/rootfs/etc/NetworkManager/system-connections</code>
1. There will be an existing Wifi configuration file, ending with the file extension <code>.nmconnection</code>. List the files in the directory to find it.
   1. <code>ls</code>
1. Copy this file and give the copy a name that makes sense. It would be a good idea to use the SSID as the name.
   1. <code>sudo cp <code>[existing Wifi name].nmconnection</code> <code>[new Wifi name].nmconnection</code>
1. Create a UUID and copy it to the clipboard or otherwise make a note of it.
   1. <code>cat /proc/sys/kernel/random/uuid</code>
1. Edit the copied <code>.nmconnection</code> file using Nano or a text editor of your choice.
   1. <code>sudo nano [new Wifi name].nmconnection</code>
1. Edit the following lines, replacing what is currently in the copied file:
   1. <code>id=[Any name to identify the connection. It can include spaces. Using the SSID here is a good idea.]</code>
   1. <code>uuid=[The just created UUID]</code>
   1. <code>ssid=[SSID for the new Wifi connection]</code>
   1. <code>auth-alg=[This probably won't need to change, but if you have problems connecting, make sure the new Wifi uses this authentication algorithm.]</code>
   1. <code>key-mgmt=[This probably won't need to change, but if you have problems connecting, make sure the new Wifi uses this method of key management.]<code>
   1. <code>psk=[password for new SSID, in plain text]</code>
1. Save the <code>.nmconnection</code> file and exit Nano.
1. Unmount the SD card and load it into the RPi.
1. Power on the RPi.

Upon boot, the RPi will connect to an available configured Wifi. If the newly added Wifi configuration is the only available Wifi, then it will connect. If multiple configured Wifi connections are available, the RPi will connect to what it determines to be the best connection, so you might need to arrange to disable other configured Wifi access points to test the new configuration on the RPi.

Multiple <code>.nmconnection</code> configuration files can exist, and the RPi will connect to the best configured Wifi that is available. These Wifi instructions may seem different than what has been done in the past. Raspberry Pi OS moved to the Network Manager style of configuration file starting with the Bookworm distribution.

# Confirmed Raspberry Pi OS and RetroNET Internet Adapter Combinations

The following combinations of the Raspberry Pi OS release and RetroNET Internet Adapter release have been confirmed to work together.

| Raspberry Pi OS release | RetroNET Internet Adapter release |
|---|---|
|Lite (32-bit) Debian Trixie 2025-10-01|2025.02.07.00|
|Lite (32-bit) Debian Bookworm 2024-03-15|2024.05.18.00|
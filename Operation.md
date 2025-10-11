Proper NABU and Pi shutdown procedure

It is recommended to properly shutdown the Pi and to not simply cut
power from it. Generally, powering it off without a proper shutdown
4/24/25, 21:04Blog – Petzel
12 of 51
https://web.archive.org/web/20241207125935/https://pe...
won’t be a problem but there is a slight chance it can corrupt data on
the SD card. This is the proper procedure for a safe shutdown of the
Pi.
1. SSH into the Pi.
2. Type sudo shutdown now and press Enter.
3. Observe the green activity LED on the Pi and wait 10 seconds
after it turns off before continuing.
• If you can’t see the green activity LED, wait at least 30
seconds after issuing the shutdown command before
continuing.
4. Power off the Pi, if it is not being powered by the NABU.
5. Power off the NABU.
The NABU can be powered off at any time unless it is providing
power to the Pi. Best practice will be to power off the NABU once
the Pi has finished powering down.

Add an additional Wifi connection

When moving the NABU to a new location, it is handy to add that
location’s Wifi to the Pi for use by the Internet Adapter. Since the
primary instructions include downloading “all things,” it’s not
necessary to connect the Pi and Internet Adapter to Wifi all the time,
but there may be a reason to do so.
The idea behind this method is that you can add Wifi for the Pi
without connecting a monitor and keyboard. This is done by editing
4/24/25, 21:04Blog – Petzel
13 of 51
https://web.archive.org/web/20241207125935/https://pe...
the necessary files directly on the SD card with another computer.
I’ve used this method for about a year with great success. I didn’t
occur to me until I began putting these instructions together that
most people don’t run Linux on their primary computers and
laptops. This text editing method is very simple if you can access the
partition of the SD card named “rootfs” using another computer.
Accessing this partition is simple when using Linux but in Windows
you must use the Windows Subsystem for Linux in order to access
the rootfs partition as it uses the EXT4 filesystem.
Microsoft has a guide for mounting partitions in WSL. Good luck.
https://learn.microsoft.com/en-us/windows/wsl/wsl2-mount-disk
< https://web.archive.org/web/20241207125935/https://
learn.microsoft.com/en-us/windows/wsl/wsl2-mount-disk>
Once you mount the rootfs partition of the SD card, navigate to it
using the terminal. The file must be copied and edited as root. If you
know how to do this with a GUI, you can use that option however
the instructions are written for use in a terminal.
These instructions are for an advanced user, so they won’t tell you to
when to type and to press Enter.
1. Determine where the SD card is mounted in the filesystem.
• For example, I would find the SD card (and therefore the
rootfs partition), in /media/christopher/rootfs. My Linux
distribution auto-mounts partitions in /media, my username is
christopher, and the partition name is rootfs.
• For these instructions, I will be using {mount path} to define
4/24/25, 21:04Blog – Petzel
14 of 51
https://web.archive.org/web/20241207125935/https://pe...
the path to rootfs. Replace {mount path} with your mount
path to rootfs.
2. Change the working directory to the location where Wifi
configuration is stored.
• cd /{mount path}/rootfs/etc/NetworkManager/
system-connections
3. There will be an existing Wifi configuraiton file, ending with the
file extension .nmconnection. List the files in the directory to find
it.
• ls
4. Copy this file and give the copy a name that makes sense. It
would be a good idea to use the SSID as the name.
• sudo cp {existing Wifi name}.nmconnection
{new Wifi name}.nmconnection
5. Create a UUID and copy it to the clipboard or otherwise make a
note of it.
• cat /proc/sys/kernel/random/uuid
6. Edit the copied .nmconnection file using Nano or a text editor of
your choice.
• sudo nano {new Wifi name}.nmconnection
7. Edit the following lines, replacing what is currently in the copied
file:
• id={Any name to identify the connection. It
can include spaces. Using the SSID here is a
4/24/25, 21:04Blog – Petzel
15 of 51
https://web.archive.org/web/20241207125935/https://pe...
good idea.}
• uuid={The just created UUID}
• ssid={SSID for the new Wifi connection}
• auth-alg={This probably won't need to
change, but if you have problems connecting,
make sure the new Wifi uses this
authentication algorithm.}
• key-mgmt={This probably won't need to
change, but if you have problems connecting,
make sure the new Wifi uses this method of
key managment}
• psk={password for new SSID, in plain text}
8. Save the .nmconnection file and exit Nano.
9. Unmount the SD card and load it into the Pi.
10. Power on the Pi.
Upon boot, the Pi will connect to an available configured Wifi. If the
newly added Wifi configuration is the only available Wifi, then it
will connect. If multiple configured Wifi connections are available,
the Pi will connect to what it determines to be the best connection,
so you might need to arrange to disable other configured Wifi access
points to test the new configuration on the Pi.
Multiple .nmconnection configuration files can exist, and the Pi will
connect to the best configured Wifi that is available.
These Wifi instructions may seem different than what has been done
4/24/25, 21:04Blog – Petzel
16 of 51
https://web.archive.org/web/20241207125935/https://pe...
in the past. Raspberry Pi OS moved to the Network Manager style of
configuration file starting with the Bookworm distribution.

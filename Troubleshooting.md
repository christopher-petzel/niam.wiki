Additional troubleshooting ideas will be added here as they are
identified.

Work Backwards

If you get to the end of the build and find the NABU can’t connect
to the IA, work backwards through the build instructions to
troubleshoot the issue.
If you find where you’ve made a mistake, correct the mistake by re-
working that section of the instructions. Re-work forward through
the instructions from that point to finish the IA configuration.
All commands listed are to be run on the Pi by connecting to it via
SSH.
1. Check that the Internet Adapter service is running.
• Run systemctl status
nabu_internet_adapter.service
• Look for the line which starts Active: and confirm that it says
active (running) after the colon.
◦ If after the colon you see inactive (dead) then:
4/24/25, 21:04Blog – Petzel
17 of 51
https://web.archive.org/web/20241207125935/https://pe...
▪ Quit the service status viewer by pressing the Q
key.
▪ Run sudo systemctl start
nabu_internet_adapter.service
▪ Check the status of the Internet Adapter service
again to confirm it is now running.
◦ Press the Q key to exit the status viewer.
2. Check that the Internet Adapter service does not have a
configuration error.
• Run journalctl -n10 -u
nabu_internet_adapter.service
• This will show the last 10 lines of the IA service’s run log.
• The most recent entries are last in the list.
• While viewing the list, use the right and left cursor keys to
scroll right and left.
• Pay attention to the timestamps and see if there are any errors
which have occurred during the current run of the service.
◦ Note if there are errors which have occurred in the most
recent time frame.
• Press the Q key to exit the log viewer.
• If there are current errors, review and correct the service
configuration file:
◦ Stop the service if it is running with sudo systemctl
start nabu_internet_adapter.service
◦ Edit the file with sudo nano /etc/systemd/
4/24/25, 21:04Blog – Petzel
18 of 51
https://web.archive.org/web/20241207125935/https://pe...
system/nabu_internet_adapter.service
▪ Correct any errors
◦ Make the changes active with sudo systemctl
daemon-reload
◦ Restart the service with sudo systemctl start
nabu_internet_adapter.service
3. Check that the Internet Adapter can run.
• Stop the Internet Adapter. It may not be running but attempt
to stop it in case it is running.
◦ Run sudo systemctl stop
nabu_internet_adapter.service to stop the
service.
◦ Run ./linux-arm/NABU-Internet-Adapter-84
to start the Internet Adapter in the terminal.
▪ The IA is configured to start the serial interface
automatically. Reset the NABU and it should
connect to the IA.
◦ Stop the Internet Adapter by tabbing to [ Exit ] and
pressing Enter.
4. Review the Internet Adapter configuration file.
• Run nano 'NABU Internet Adapter/config.xml' to
open the file
◦ Review the file contents to confirm that the previous
edits were made correctly.
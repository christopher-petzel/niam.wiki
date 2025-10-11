Additional troubleshooting ideas will be added here as they are identified. All commands listed are to be run on the Raspberry Pi (RPi) by connecting to it via SSH.

# Work Backwards

If you get to the end of the build and find the NABU can’t connect to the Internet Adapter (IA), work backwards through the build instructions to troubleshoot the issue.

If you find where you’ve made a mistake, correct the mistake by re-working that section of the instructions. Re-work forward through the instructions from that point to finish the configuration.

# Check That The Internet Adapter Service Is Running

1. Run <code>systemctl status nabu_internet_adapter.service</code>
1. Look for the line which starts <code>Active:</code> and confirm that it says <code>active (running)</code> after the colon.
1. If after the colon you see </code>inactive (dead)</code> then:
   1. Quit the service status viewer by pressing the <code>Q</code> key.
   1. Run <code>sudo systemctl start nabu_internet_adapter.service</code>
1. Check the status of the Internet Adapter service again (step 1) to confirm it is now running.
1. Press the <code>Q</code> key to exit the status viewer.

# Check Internet Adapter Service For A Configuration Error

1. Run <code>journalctl -n10 -u nabu_internet_adapter.service</code>
1. This will show the last 10 lines of the IA service’s run log.
1. The most recent entries are last in the list.
1. While viewing the list, use the right and left cursor keys to scroll right and left.
1. Pay attention to the timestamps and see if there are any errors which have occurred during the current run of the service.
   1. Note if there are errors which have occurred in the most recent time frame.
1. Press the <code>Q</code> key to exit the log viewer.
1. If there are current errors, review and correct the service configuration file:
   1. Stop the service if it is running with <code>sudo systemctl start nabu_internet_adapter.service</code>
   1. Edit the file with <code>sudo nano /etc/systemd/system/nabu_internet_adapter.service</code>
      1. Correct any errors and save the file.
   1. Make the changes active with <code>sudo systemctl daemon-reload</code>
   1. Restart the service with <code>sudo systemctl start nabu_internet_adapter.service</code>

# Check That The Internet Adapter Application Can Run

Instead of running the IA as a service, run the IA directly in the terminal with a TUI.

1. Stop the Internet Adapter service. It may not be running but attempt to stop it in case it is running.
   1. Run <code>sudo systemctl stop nabu_internet_adapter.service</code> to stop the service.
1. Run <code>./linux-arm/NABU-Internet-Adapter-84</code> to start the Internet Adapter in the terminal with a TUI.
1. The IA is configured to start the serial interface automatically. Reset the NABU and it should connect to the IA.
1. Stop the Internet Adapter by tabbing to <code>Exit</code> and pressing Enter.

# Review The Internet Adapter Configuration File

1. Stop the Internet Adapter service. It may not be running but attempt to stop it in case it is running.
   1. Run <code>sudo systemctl stop nabu_internet_adapter.service</code> to stop the service.
1. Run <code>nano 'NABU Internet Adapter/config.xml'</code> to open the file.
1. Review the file contents to confirm that the previous edits were made correctly.
   1. Save any changes if errors are found.
1. Restart the IA service with <code>sudo systemctl start nabu_internet_adapter.service</code>
# Sysmon Telemetry

**Sysmon,** short for sysmon, is a windows system service that monitors and logs system activity to the windows event log and remains persistent across system reboots. 

Sysmon collects information such as process execution, network connections and file modifications. 

In conjuction with SIEM agents like wazuh, sysmon sends the logged information to the central manager for further analysis.

### Key capabilities of sysmon

- Logs process creation with full command line for both current and parent processes.
- Records the hash of process image files using SHA1 (the default), MD5, SHA256 or IMPHASH.
- Multiple hashes can be used at the same time.
- Includes a process GUID in process create events to allow for correlation of events even when Windows reuses process IDs.
- Includes a session GUID in each event to allow correlation of events on same logon session.
- Logs loading of drivers or DLLs with their signatures and hashes.
- Logs opens for raw read access of disks and volumes.
- Optionally logs network connections, including each connection’s source process, IP addresses, port numbers, hostnames and port names.
- Detects changes in file creation time to understand when a file was really created. Modification of file create timestamps is a technique commonly used by malware to cover its tracks.
- Automatically reload configuration if changed in the registry.
- Rule filtering to include or exclude certain events dynamically.
- Generates events from early in the boot process to capture activity made by even sophisticated kernel-mode malware.

## Sysmon Installation.

- Download Sysmon from [sysmon-sysinternals | Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- Extract the contents of the ZIP file to a folder on your system.
- Sysmon requires configuration XML file that defines what events should be logged. Best practice to use community templates like the popular “SwiftOnSecurity” config. Download the file to same folder as the zip file.
- Navigate to the folder where sysmon is extracted, and run the following command to install sysmon as a service, and apply the configuration:

```bash
./sysmon.exe -accepteula -i sysmonconfig-export.xml
```

![Sysmon 4.PNG](Sysmon_4.png)

- Navigate to Event Viewer as an administrator, and confirm that **sysmon** is running and collecting logs.

![Sysmon 5.PNG](Sysmon_5.png)

## Connecting Sysmon to Wazuh

Sysmon is recording data, but wazuh doesn’t know it exists. To change that, wazuh configuration file should be edited to tell it to read the sysmon event channel.

- Open notepad as administrator. use the file option and click open.
- Navigate to the `C:\Program Files (x86)\ossec-agent\` and select the `ossec.conf`
- Make sure you use the “.*”(All files) on the file-type selection.
- Add the following block of code right below the existing `</localfile>` tags
    
    ```bash
    <localfile>
      <location>Microsoft-Windows-Sysmon/Operational</location>
      <log_format>eventchannel</log_format>
    </localfile>
    ```
    
- Restart the wazuh Agent so it reads the new configuration using the command below.
    
    ```bash
    Restart-Service WazuhSvc
    ```
    
    Use powershell in Administrator mode.
    

**Verify in the wazuh Dashboard.**

- Open your Wazuh Dashboard in your web browser.
- Go to **Threat Intelligence** →**Threat hunting→** **Events.**
- In the search bar at the top, type `sysmon` and hit enter.

You will now see alerts triggering for Process Creation (Event ID 1) and Network Connections (Event ID 3)

![Wazuh sysmon.PNG](Wazuh_sysmon.png)
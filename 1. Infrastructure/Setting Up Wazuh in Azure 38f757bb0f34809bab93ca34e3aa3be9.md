# Setting Up Wazuh in Azure

I have used the Azure student $100 offer. This offer will help me build a wazuh machines.

**Goal: Deploy wazuh instance using a highly efficient, budget-friendly tier (`Standard_B2s`).**

The Azure Linux VM setup was straightforward. I used this youtube link [https://youtu.be/yXRJETPxCzc?si=LJ-oyDx7bxPH7ZOf](https://youtu.be/yXRJETPxCzc?si=LJ-oyDx7bxPH7ZOf) as reference point. MInor changes were made.

![Azure portal.png](Setting%20Up%20Wazuh%20in%20Azure/Azure_portal.png)

Most critical settings are located within the Basics, Disks, and Networking tabs. **Restrict the inbound ports to my specific public IP**

**Configuration Strategy**

1. Resource group. Put the both VMs in the same group. for deletion purposes.
2. Authentication. Choose SSH Public key rather than a password. Azure will generate the .pem file for download. function.
3. Network Isolation. Do not use Azure's default "allow all" inbound rules. For both VMs, you must set the source of my inbound firewall rules to MY IP to lock down administrative interfaces.**Connecting to Wazuh platform on Ubuntu Vm Azure cloud**
I used Powershell for this connection.

First, I navigated to the section I downloaded the SSH configuration file.`cd ~/Downloads`
Second, I secure the key using windows commands equivalent to linux chmod 400. i.e 4 means I have the I (owner) have the read permission, while the group and others have no permissions to the file.

1. **Stripping Inherited Permissions**`icacls .\azure-ssh-key.pem /inheritance:ricalcs` windows command-line utility used to display or modify Access Control Lists (ACLs) for files and folders.`.\azure-ssh-key.pem` target file being modified`/inheritance:r` r stands for remove. The command tells windows to break the connection btwn the file and folder it resides in, deleting all permission that were automatically passed down from the parent folder.
2. **Granting Exclusive Access**`icacls .\azure-ssh-key.pem /grant:r "$($env:USERNAME):(R)"grant` adds a new explicit permission entry to the file.`:r` Replace. It ensures that old permissions attached to the file are completely overwritten by this new rule.`$($env:USERNAME)` Dynamic PowerShell environment variable. adds your exact windows login name.`:(R)` specifies the Read-only access permission

Windows doesn't use Linux commands because it relies on the NFTS file system, which manages permissions through Access control lists (ACL).

Thirdly, Connect to the server using the SSH command.

`ssh -i .\azure-ssh-key.pem azureuser@<YOUR_PUBLIC_IP>`

Public-IP is derived from your azure virtual machine.

Finally run the Wazuh Installation Script. Once logged in the Linux server use the below command to install wazuh.

`curl -o wazuh-install.sh https://packages.wazuh.com/4.8/wazuh-install.sh` it installs the script to a file called wazuh-install.sh

`sudo bash ./wazuh-install.sh -a` Run the script to download and install all wazuh components.

**Hardening my wazuh cloud Platform**

To ensure that my platform is safe and secure, I restricted access to my IP address. The IP address will be dynamic, i.e change frequently based on my WIFI connection setup.

Table 1 shows port, services and their importance to my setup.

| **Port** | **Protocol** | **Service** | **Source Allowed** | **Action** |
| --- | --- | --- | --- | --- |
| **22** | TCP | **SSH:** Used for secure command-line access to manage the Ubuntu server. | Your Public IP (`My IP`) | Allow |
| **443** | TCP | **HTTPS:** Used to access the visual Wazuh SIEM Dashboard via a web browser. | Your Public IP (`My IP`) | Allow |
| **1514** | TCP | **Agent Communication:** The dedicated channel for endpoints to ship encrypted Sysmon/Audit logs to the manager. | Your Public IP (`My IP`) | Allow |
| 1515 | TCP | **Agent Communication:** 
This channel responsible for enrollment and authorization of agents to the Wazuh platform. | Your Public IP (`My IP`) | Allow |

At longlast, I set up an active wazuh ready for configuration and detection.

![Wazuh Portal.png](Setting%20Up%20Wazuh%20in%20Azure/Wazuh_Portal.png)
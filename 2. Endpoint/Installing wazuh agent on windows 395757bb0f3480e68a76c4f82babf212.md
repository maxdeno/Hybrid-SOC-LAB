# Installing wazuh agent on windows.

****For installing wazuh agents is a straight-forward process.

It starts from the wazuh dashboard. The process is as follows.

1. Create a new agent from the wazuh dashboard.
2. Select the environment that you need to install the agent. For example, Windows.
3. Set the name of your machine.
4. Copy the executable script set by the wazuh dashboard.
5. Paste and run the script in your machine terminal.
6. Run the Wazuh start command 

```bash
NEW Wazuh start
```

However I run into issues when installing the Wazuh agent into my windows machine.

My agent was not communicating to the wazuh dashboard for enrollment, This is because I had not enabled port 1515 on my Azure firewall configuration.

My troubleshooting process involved:

1. Checking my Wazuh-windows agent connection status using 

```bash
Test-NetConnection -ComputerName <MY_AZURE_IP> -Port 1514
```

This proved my home network and Azure firewall was successfully allowing the traffic through to the windows agent and wazuh vm.

b. Manual registration through the Azure Linux VM.

I sshed into the Azure VM, and run the registration tool.

```bash
sudo /var/ossec/bin/manage_agents
```

I chose the following options: A for Add, Name = WIndows-Victim, IP: Any.

The system displayed a new ID and a key. I copied the key and ID for importing the key on Windows VM.

I run the `agent-auth` tool in my windows powershell machine to register the agent.

```bash
& "C:\Program Files (x86)\ossec-agent\agent-auth.exe" -m <Wazuh-IP-address> -k <PASTE_THE_KEY_YOU_COPIED_HERE>
```

Finally I restarted the wazuh service, however, the problem persisted.

c. **Creating and allowing port 1515 on the Azure firewall.**

On the Azure firewall configuration panel, I created a firewall rule to allow traffic via port 1515.

This solution solved my problem. 

Finally, my victim machine is ready to be attacked.

![Windows victim Agent.png](Installing%20wazuh%20agent%20on%20windows/Windows_victim_Agent.png)

Also, the agent can communicate with wazuh manager.

![Agent status.png](Installing%20wazuh%20agent%20on%20windows/Agent_status.png)
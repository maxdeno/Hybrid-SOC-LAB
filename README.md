# Cloud-Based SOC Lab Environment: Infrastructure & Endpoint Monitoring

## Project Overview
This project documents the foundational setup and implementation of a cloud-based Security Operations Center (SOC) lab environment. The objective is to provision a functional monitoring infrastructure and deploy security agents on target endpoints to establish a baseline for network and host-level visibility, logging, and event correlation.

---
![Lab-structure.png](Lab%20structure.png)

As the diagram shows, the Kali Linux machine will attack windows services. The wazuh agent installed on windows will detect all traffic and send to the Wazuh manager via the internet.

I, the SOC analyst, will create rules for detection ensuring that no event goes without being detected. Additionally, I will implement mitigation strategies to harden my windows victim machine.

*The implementation phases:*

## 🏗️ Phase 1: Infrastructure & SIEM Deployment

### [Setting Up Wazuh in Azure](./01.%20Infrastructure/Azure_Provisioning.md)
Detailed procedures for provisioning the telemetry hub within Microsoft Azure.
* **VM Provisioning:** Configuring a Ubuntu Linux instance with optimized compute resource allocations to support the Wazuh indexer, manager, and dashboard components.
* **Network Controls:** Implementation of Azure Network Security Groups (NSGs) to restrict inbound/outbound traffic, securing management interfaces (SSH, HTTPS) to specific source IPs.
* **Stack Initialization:** Step-by-step installation and health verification of the core Wazuh services.

### [Building a Kali Linux Docker Image](./1 Infrastructure/Kali_Docker.md)
Containerizing the adversary environment to create a lightweight, disposable, and reproducible attack platform.
* **Dockerfile Design:** Customizing a minimal Kali Linux base image with essential penetration testing tools.
* **Network Isolation:** Configuring Docker networking to allow the container to route traffic towards target endpoints while maintaining proper operational boundaries.

---

## 🛡️ Phase 2: Endpoint Monitoring

### [Installing Wazuh Agent on Windows VM](./2%20Endpoints/Windows_Agent.md)
Configuring telemetry generation on a target Windows endpoint to simulate a corporate workstation environment.
* **Agent Deployment:** Step-by-step installation of the MSI package via command-line or the GUI Agent Manager utility.
* **Enrollment & Handshake:** Authenticating the agent with the Azure-hosted Wazuh manager over secure ports (1514/1515).
* **Telemetry Verification:** Checking local logs (`ossec.log`) and the main Wazuh dashboard to confirm real-time event streaming.

---

## 🔍 Phase 3: Advanced Endpoint Telemetry

### [Deploying Sysmon & SIEM Integration](./3%20Sysmon_Integration/Sysmon_Integration.md)
Enhancing Windows endpoint visibility by deploying System Monitor (Sysmon) to capture granular system-level activity and forwarding it to the SIEM.
* **Sysmon Deployment:** Installing Sysmon as a persistent Windows service to log deep system activity, including process creations, early boot activity, and raw disk access.
* **Tuning & Configuration:** Applying community-driven rulesets (like the SwiftOnSecurity configuration) to filter noise and prioritize high-fidelity security events, mapping process hashes (SHA1/SHA256) and GUIDs.
* **SIEM Pipeline:** Modifying the Wazuh agent configuration (`ossec.conf`) to ingest the `Microsoft-Windows-Sysmon/Operational` event channel and validating telemetry parsing (Event IDs 1 and 3) within the Wazuh Threat Hunting Dashboard.

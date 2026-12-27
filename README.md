# Visualizing Active Directory Performance Metrics with Cacti

![Cacti](https://img.shields.io/badge/Monitoring-Cacti-blue)
![Platform](https://img.shields.io/badge/Platform-Windows%20Server-0078D4)
![Technology](https://img.shields.io/badge/Protocol-SNMP-green)
![Category](https://img.shields.io/badge/Category-Infrastructure%20Monitoring-orange)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-brightgreen)

## 1. Introduction

Active Directory Domain Services (AD DS) is a critical component of a Windows domain environment. It provides authentication, authorization, directory services, and centralized management of users and computers.

If a Domain Controller experiences high CPU usage, memory pressure, disk problems, or network connectivity issues, domain authentication and other directory services may be affected.

**Cacti** is an open-source monitoring and graphing platform built around RRDtool. It collects time-series data from monitored devices and presents that information through customizable graphs and dashboards.

In this project, we will use Cacti to visualize performance information from Windows Server systems hosting Active Directory.

### What you will learn

- Understand how Cacti, SNMP, and RRDtool work together.
- Configure SNMP monitoring on Windows Server.
- Add Domain Controllers as devices in Cacti.
- Create graphs for available system performance metrics.
- Understand how to collect additional Active Directory performance counters.
- Configure threshold-based alerts.
- Understand the difference between performance metrics and Windows Security Event Logs.

> **Important technical note:** SNMP does not automatically expose Windows Security Event Logs. Standard SNMP monitoring and Windows Event Log collection are separate processes. This project focuses on performance monitoring through Cacti; security event monitoring requires an additional collection method.

---

## 2. Project Architecture

The monitoring architecture consists of Windows Domain Controllers, an SNMP agent, and a centralized Cacti monitoring server.

```text
                 +----------------------------+
                 |       Cacti Server         |
                 |                            |
                 |  Cacti Web Interface       |
                 |  Poller                    |
                 |  RRDtool                   |
                 |  Graphs and Dashboards    |
                 +-------------+--------------+
                               |
                         SNMP Polling
                          UDP Port 161
                               |
             +-----------------+-----------------+
             |                                   |
    +--------v---------+                +--------v---------+
    | Domain Controller|                | Domain Controller|
    |      DC01        |                |      DC02        |
    |                  |                |                  |
    | Active Directory |                | Active Directory |
    | DNS / Netlogon   |                | DNS / Netlogon   |
    | Windows SNMP     |                | Windows SNMP     |
    +------------------+                +------------------+
```

### How the architecture works

1. The Windows SNMP service exposes the information supported by its SNMP agent.
2. Cacti polls the Domain Controllers using the configured SNMP credentials.
3. Cacti stores collected time-series values in RRDtool databases.
4. Graph templates display the collected information.
5. Threshold monitoring can generate notifications when configured limits are exceeded.

Cacti uses devices, data sources, graph templates, and pollers to organize the monitoring process.

---

## 3. Lab Environment

The following environment is an example. Replace the IP addresses and hostnames with the values used in your lab.

| Component | Example configuration |
|---|---|
| Monitoring Server | Ubuntu Server 24.04 |
| Monitoring Platform | Cacti |
| Domain Controller 01 | Windows Server 2022 |
| Domain Controller 01 IP | 192.168.1.10 |
| Domain Controller 02 | Windows Server 2022 |
| Domain Controller 02 IP | 192.168.1.11 |
| Cacti Server IP | 192.168.1.20 |
| Monitoring Protocol | SNMP |
| SNMP Port | UDP 161 |
| Data Storage | RRDtool |
| Web Interface | `http://192.168.1.20/cacti` |

### Prerequisites

Before starting, make sure you have:

- A working Active Directory domain.
- Administrative access to the Windows Domain Controllers.
- Administrative access to the Cacti server.
- Network connectivity between the Cacti server and Domain Controllers.
- A supported Cacti installation with its required dependencies.
- SNMP access configured on the Windows servers.
- Firewall rules that permit the required monitoring traffic.

**Network requirements**

| Source | Destination | Protocol / Port | Purpose |
|---|---|---|---|
| Cacti Server | Domain Controllers | UDP 161 | SNMP polling |
| Domain Controllers | Cacti Server | ICMP, if enabled | Device availability checks |
| Administrator Workstation | Cacti Server | TCP 80/443 | Web interface |

Use HTTPS for the Cacti web interface in a production environment.

---

## 4. Understanding the Monitoring Components

### 4.1 Cacti

Cacti provides the web interface for device management, data collection, graph creation, and monitoring dashboards.

Official project: https://www.cacti.net/

### 4.2 SNMP

Simple Network Management Protocol (SNMP) allows a monitoring application to retrieve information from an SNMP-enabled device.

For this project:

- Windows Server acts as the SNMP agent.
- Cacti acts as the SNMP manager.
- Cacti sends polling requests.
- The Windows SNMP agent responds with the information it supports.

Microsoft's built-in Windows SNMP implementation supports SNMPv1 and SNMPv2c, not SNMPv3. It is also a legacy technology that Microsoft may change or make unavailable in future versions.

For production environments, consider a modern monitoring agent or another supported collection method if SNMPv3, stronger authentication, or encryption is required.

### 4.3 RRDtool

RRDtool stores time-series data in Round Robin Database files and supports the graphing functionality used by Cacti.

For example, Cacti can collect network interface traffic periodically and display how traffic changes over time.

---

## 5. Installing and Configuring SNMP on Windows Server

### Step 1: Install the SNMP Service

On each Windows Domain Controller:

1. Open **Server Manager**.
2. Select **Manage**.
3. Select **Add Roles and Features**.
4. Continue to the Features page.
5. Locate and select **SNMP Service**.
6. Complete the installation wizard.

You can also check whether the feature is available through PowerShell:

```powershell
Get-WindowsFeature *SNMP*
```

On supported Windows Server versions, installation can be performed with:

```powershell
Install-WindowsFeature SNMP-Service
```

Verify the service:

```powershell
Get-Service SNMP
```

Start the service if necessary:

```powershell
Start-Service SNMP
```

### Step 2: Configure the SNMP Community String

1. Open the Windows Services console by running:

   ```powershell
   services.msc
   ```

2. Locate **SNMP Service**.
3. Right-click and select **Properties**.
4. Open the **Security** tab.
5. Under Accepted community names, add a community string.
6. Set the community permission to **READ ONLY**.
7. Under Accept SNMP packets from these hosts, select the option that restricts requests to specific hosts.
8. Add the Cacti server IP address.

Example lab community string:

```text
CactiReadOnlyLab
```

Avoid using `public` in production. Community strings are not encrypted by SNMPv1/v2c, so use a unique value and restrict network access.

### Step 3: Configure Windows Firewall

Allow SNMP polling only from the Cacti server.

Run the following PowerShell command on the Domain Controller:

```powershell
New-NetFirewallRule `
    -DisplayName "Allow SNMP from Cacti Server" `
    -Direction Inbound `
    -Protocol UDP `
    -LocalPort 161 `
    -RemoteAddress 192.168.1.20 `
    -Action Allow
```

Replace `192.168.1.20` with your Cacti server IP.

Review your existing firewall policy before adding rules. Confirm that the final effective policy permits the intended traffic and blocks unauthorized sources.

### Step 4: Restart the SNMP Service

```powershell
Restart-Service SNMP
```

Verify that the service is running:

```powershell
Get-Service SNMP
```

Expected status:

```text
Status   Name
------   ----
Running  SNMP
```

---

## 6. Testing SNMP Connectivity

Before adding a Domain Controller to Cacti, verify that the Cacti server can communicate with its SNMP agent.

On an Ubuntu-based Cacti server, install the Net-SNMP utilities:

```bash
sudo apt update
sudo apt install snmp -y
```

Test the SNMP agent:

```bash
snmpwalk -v2c -c CactiReadOnlyLab 192.168.1.10 1.3.6.1.2.1.1
```

Replace the community string and IP address with your actual lab values.

The OID `1.3.6.1.2.1.1` represents the standard SNMP system group.

A successful response may include information such as:

- System description.
- System uptime.
- System name.
- System location.

If the command times out, investigate:

- Whether the SNMP service is running.
- Whether the community string matches.
- Whether the Cacti server is on the allowed-host list.
- Whether UDP 161 is permitted through the firewall.
- Whether the SNMP agent supports the requested OID.

**Expected result:** The Cacti server can retrieve supported SNMP information from the Domain Controller.

---

## 7. Installing Cacti

Cacti requires a web server, PHP, a database, RRDtool, and the appropriate supporting packages.

Installation instructions vary by operating system and Cacti release. Use the official installation documentation rather than relying on an old, version-specific command sequence.

Official documentation: https://docs.cacti.net/

### General installation workflow

1. Prepare a supported Linux server.
2. Install and configure the required database.
3. Install and configure Apache or Nginx.
4. Install the required PHP extensions.
5. Install RRDtool and the required SNMP utilities.
6. Download the supported Cacti release from the official project.
7. Configure the Cacti application and database.
8. Configure the poller and scheduled polling.
9. Complete the browser-based installation wizard.

After installation, open:

```text
http://192.168.1.20/cacti
```

Replace the example IP address with your Cacti server address.

Follow the setup wizard and configure the administrator account.

> Do not assume that every Cacti installation has the same default username or password. Follow the credentials and password setup instructions for the release you install. Change any initial credentials immediately.

---

## 8. Exercise 1: Configure SNMP on Domain Controllers

**Objective:** Enable read-only SNMP monitoring and restrict access to the Cacti server.

### Steps

1. Install the SNMP Service feature.
2. Open the SNMP Service properties.
3. Configure a unique read-only community string.
4. Restrict accepted SNMP requests to the Cacti server IP.
5. Configure the Windows Firewall.
6. Restart the SNMP service.
7. Test connectivity using `snmpwalk`.

### Expected output

- SNMP service is running.
- The community string is configured.
- Only the authorized monitoring server can poll the agent.
- The Cacti server can retrieve supported SNMP system information.

---

## 9. Exercise 2: Add Domain Controllers to Cacti

**Objective:** Register the Domain Controllers as monitored devices.

### Steps

1. Log in to the Cacti web interface.
2. Open **Console**.
3. Navigate to **Management → Devices**.
4. Select the option to add a device.
5. Enter the Domain Controller description.
6. Enter its hostname or IP address.
7. Select a suitable device template.
8. Configure the SNMP version and community credentials.
9. Save the device.
10. Check the device status and SNMP availability.

Example device information:

| Setting | Value |
|---|---|
| Description | AD-DC01 |
| Hostname | 192.168.1.10 |
| SNMP Version | SNMPv2c |
| Community | CactiReadOnlyLab |
| Port | 161 |
| Device Template | Compatible Windows or generic template |

The available device templates depend on the Cacti release and installed templates.

**Important:** Selecting a Windows template does not automatically make every Windows performance counter available. The template must have compatible data sources and queries for the SNMP information exposed by the target.

### Expected output

- The Domain Controller appears in the Cacti device list.
- SNMP communication succeeds.
- Device availability information is displayed.
- Compatible data queries can be used to create graphs.

---

## 10. Exercise 3: Create Performance Graphs

**Objective:** Visualize system performance information collected from the Domain Controllers.

### Important distinction

The built-in Windows SNMP agent does not automatically expose every Windows Performance Monitor counter.

Standard SNMP information commonly includes system and network-interface information. To graph CPU, memory, disk, or Active Directory-specific counters, you may need:

- A compatible Windows SNMP extension agent.
- A supported monitoring agent that exposes the required metrics.
- A custom SNMP extension with documented OIDs.
- A Cacti data input method that retrieves the required values through another supported interface.

Do not assume that a graph can be created simply because a metric exists in Windows Performance Monitor.

### Steps

1. Open **Console → Management → Devices**.
2. Select the Domain Controller.
3. Review its available data queries.
4. Select the graph types supported by the configured device template.
5. Open the graph creation page.
6. Select the available graph templates.
7. Create the graphs.
8. Open the graph view and confirm that data is being collected.

### Recommended monitoring metrics

| Metric | Why it matters |
|---|---|
| CPU utilization | Identifies processor pressure |
| Available memory | Helps detect memory shortages |
| Disk utilization | Identifies storage capacity issues |
| Network interface traffic | Helps identify network usage and abnormal traffic |
| System uptime | Helps identify unexpected restarts |
| Network interface errors | Helps identify connectivity or hardware issues |

### Active Directory-specific performance counters

For more detailed AD DS monitoring, consider collecting relevant Windows Performance Monitor counters through an appropriate extension or custom collection method.

Examples include:

| Performance counter | Purpose |
|---|---|
| NTDS - LDAP Searches/sec | Measures LDAP search activity |
| NTDS - LDAP Bind Time | Helps evaluate LDAP bind performance |
| NTDS - DRA Pending Replication Synchronizations | Helps identify replication backlog |
| NTDS - ATQ Outstanding Queued Requests | Indicates queued directory requests |
| NTDS - Database Cache % Hit | Helps evaluate database cache efficiency |

The exact counter names and availability depend on the Windows Server version and installed AD DS components. Validate the counters using Performance Monitor before building a custom collection pipeline.

### Expected output

- Supported system metrics are collected.
- Graphs display historical values.
- Administrators can identify performance trends.
- Additional AD DS counters are available when the required collection method has been configured.

---

## 11. Exercise 4: Monitor Active Directory Logon Events

**Objective:** Understand how to monitor successful logons, failed logons, and account lockouts.

### Important: SNMP does not automatically collect Security Event Logs

The original idea of creating a Cacti graph template and selecting an SNMP OID for Event IDs such as 4624 or 4625 is not valid with a standard Windows SNMP installation.

Windows Security Event Logs are stored in the Windows Event Log system. They are not automatically converted into SNMP counters.

Relevant Windows Security Event IDs include:

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |
| 4648 | Logon attempted using explicit credentials |
| 4740 | User account locked out |
| 4767 | User account unlocked |
| 4771 | Kerberos pre-authentication failed |
| 4776 | Credential validation |

### Recommended collection approach

For security-event monitoring, use a dedicated Windows Event Log collection platform or build a custom pipeline.

A practical architecture is:

```text
Windows Domain Controller
          |
          v
Windows Security Event Log
          |
          v
Event Collection Agent
          |
          v
Log Management Platform
          |
          v
Searches, Dashboards and Alerts
```

Possible collection platforms include:

- Splunk Universal Forwarder.
- Windows Event Forwarding (WEF).
- Grafana Alloy with Loki.
- Microsoft Sentinel.

Cacti can remain responsible for performance graphs while a log-management platform handles security events.

### Optional advanced integration

If you specifically want security-event counts displayed in Cacti, build a separate, controlled data pipeline:

1. Collect selected Windows Security Events.
2. Count events over a defined time window.
3. Expose the counts through a custom SNMP extension or another supported Cacti data input method.
4. Define the data source and graph template in Cacti.
5. Validate the values against the original Windows Event Logs.

This requires custom development and maintenance. It is not a built-in Cacti or Windows SNMP feature.

### Expected output

- You understand which Windows events are relevant to AD security.
- Security events are collected through an appropriate log collection platform.
- Performance metrics and security logs are not incorrectly treated as the same data type.

---

## 12. Exercise 5: Configure Performance Threshold Alerts

**Objective:** Notify administrators when monitored performance metrics exceed defined limits.

Cacti supports threshold-based alerting through the **Thold plugin**.

The plugin can monitor graph data and generate notifications through supported methods such as email, syslog, and SNMP traps.

Official project: https://github.com/Cacti/plugin_thold

### Step 1: Install the Thold plugin

1. Download the version of Thold compatible with your installed Cacti release.
2. Follow the plugin installation instructions.
3. Open Cacti's Plugin Management section.
4. Install and enable the plugin.
5. Grant the appropriate permissions to monitoring users.

Check plugin compatibility before installation. The current plugin documentation specifies compatibility requirements.

### Step 2: Configure notification settings

1. Open the Cacti configuration settings.
2. Locate the mail and reporting configuration.
3. Configure the SMTP server and sender details.
4. Test email delivery.
5. Configure notification recipients and threshold behavior.

### Step 3: Create a threshold

After a suitable performance graph and data source exist:

1. Open the relevant graph.
2. Create or select an appropriate threshold template.
3. Configure the high and low limits.
4. Configure how long the threshold must remain exceeded before an alert is triggered.
5. Associate the threshold with the required graph or data source.
6. Configure notification behavior.

Example lab thresholds:

| Metric | Warning | Critical |
|---|---:|---:|
| CPU utilization | 80% | 90% |
| Memory utilization | 85% | 95% |
| Disk utilization | 80% | 90% |

These are illustrative starting points, not universal production values. Tune thresholds based on workload, capacity, and historical baselines.

### Expected output

- Thresholds are associated with monitored data sources.
- Cacti detects configured threshold violations.
- Administrators receive notifications through the configured notification method.

---

## 13. Exercise 6: Build an Active Directory Monitoring Dashboard

**Objective:** Create a dashboard that gives administrators a clear view of Domain Controller health.

### Recommended dashboard sections

**1. Domain Controller Availability**

- Device availability.
- SNMP polling status.
- System uptime.
- Last successful data collection.

**2. System Performance**

- CPU utilization, when exposed by the configured data source.
- Available memory.
- Disk utilization.
- Network traffic.

**3. Active Directory Performance**

- LDAP search activity.
- LDAP bind performance.
- Replication-related counters.
- Netlogon-related counters.

These AD-specific values require a compatible collection method and must not be assumed to exist in standard SNMP data.

**4. Security Monitoring**

Security events should be displayed using a separate log-management integration. If custom event-count data has been exported into Cacti, clearly label its source and collection interval.

### Expected output

A centralized monitoring view that helps administrators understand Domain Controller availability, performance trends, and the status of configured monitoring data sources.

---

## 14. Troubleshooting

### Problem 1: Cacti cannot communicate with the SNMP agent

**Possible causes:**

- SNMP service is stopped.
- Incorrect community string.
- Cacti server is not included in the allowed-host list.
- UDP 161 is blocked.
- Incorrect IP address or routing.

**Checks on Windows:**

```powershell
Get-Service SNMP
```

```powershell
Get-NetFirewallRule |
    Where-Object DisplayName -Like "*SNMP*"
```

**Test from the Cacti server:**

```bash
snmpwalk -v2c -c CactiReadOnlyLab 192.168.1.10 1.3.6.1.2.1.1
```

### Problem 2: Device is available but graphs are empty

**Possible causes:**

- The selected graph template is incompatible.
- The requested OID is not exposed by the SNMP agent.
- The data query has not completed.
- The poller is not running correctly.
- The data source has not received valid values yet.

**Recommended checks:**

1. Confirm SNMP connectivity with `snmpwalk`.
2. Check the OIDs required by the graph template.
3. Review Cacti's polling and data-source status.
4. Review Cacti logs for errors.
5. Confirm that the required data query is supported by the device.

### Problem 3: CPU and memory graphs are missing

**Cause:** The standard Windows SNMP agent may not expose the required performance counters.

**Solution:**

- Confirm whether the selected SNMP extension exposes those counters.
- Use a compatible Windows monitoring extension or agent.
- Configure a custom data input method if appropriate.
- Use a separate monitoring platform if the required metrics cannot be reliably exposed to Cacti.

### Problem 4: Security events are not appearing

**Cause:** Windows Security Event Logs are not automatically exported as SNMP metrics.

**Solution:**

Use a Windows Event Log collection solution such as Splunk, Windows Event Forwarding, Grafana Alloy with Loki, or Microsoft Sentinel.

Do not create graph templates around Event IDs unless a separate collection pipeline has converted those events into data that Cacti can poll.

### Problem 5: Email notifications are not working

**Possible causes:**

- Incorrect SMTP configuration.
- Firewall restrictions.
- Incorrect recipient address.
- Mail relay authentication failure.
- Incorrect Thold configuration.

**Recommended checks:**

1. Test email delivery from Cacti.
2. Verify SMTP connectivity.
3. Review Cacti and plugin logs.
4. Confirm that the threshold is associated with the intended data source.

---

## 15. Security Best Practices

When monitoring Domain Controllers, security must be a priority.

- Use a unique SNMP community string rather than the default `public`.
- Configure read-only SNMP access wherever possible.
- Restrict SNMP requests to the Cacti server IP.
- Never expose UDP 161 to the public internet.
- Use network segmentation and firewall restrictions.
- Remember that SNMPv1/v2c community strings are not encrypted.
- Consider a modern monitoring agent or SNMPv3-capable alternative for production requirements.
- Use HTTPS for the Cacti web interface.
- Use strong administrator credentials and role-based access.
- Keep Cacti, its plugins, RRDtool, PHP, and the operating system updated.
- Do not commit passwords, community strings, SMTP credentials, or other secrets to GitHub.
- Monitor the monitoring server itself.

---


## 16. Learning Outcomes

After completing this project, you should understand:

- How Cacti collects and visualizes monitoring data.
- How SNMP communication works between a monitoring server and Windows Server.
- How to configure read-only SNMP access.
- How to add Domain Controllers as Cacti devices.
- How Cacti uses data sources and graph templates.
- Why additional extensions may be needed for Windows performance counters.
- How threshold-based monitoring and notifications work.
- Why Windows Security Event Logs require a separate collection pipeline.
- How to apply basic security controls to infrastructure monitoring.

---

## 17. Official Documentation and References

Use these resources for further learning and version-specific configuration:

| Resource | Description |
|---|---|
| [Cacti Official Website](https://www.cacti.net/) | Project overview and downloads |
| [Cacti Documentation](https://docs.cacti.net/) | Installation and administration |
| [Cacti Device Management](https://github.com/Cacti/documentation/blob/develop/Devices.md) | Adding and configuring monitored devices |
| [Cacti Templates](https://github.com/Cacti/documentation/blob/develop/Templates.md) | Data, device, and graph templates |
| [Cacti Thold Plugin](https://github.com/Cacti/plugin_thold) | Threshold monitoring and notifications |
| [Microsoft SNMP Documentation](https://learn.microsoft.com/en-us/windows/win32/snmp/snmp-start-page) | Windows SNMP implementation |
| [Microsoft SNMP Feature Guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/cannot-install-snmp-wmisnmpprovider) | SNMP feature status and installation guidance |
| [Windows Server Feature Comparison](https://learn.microsoft.com/en-us/windows-server/get-started/editions-comparison) | Windows Server feature availability |

---

## 18. Conclusion

In this project, we explored how Cacti can be used to visualize performance information from Windows servers hosting Active Directory Domain Services.

By configuring SNMP, adding Domain Controllers to Cacti, creating graphs, and setting up thresholds, administrators can build a centralized view of infrastructure performance.

The most important design principle is to use the right collection method for the right type of information:

- **Cacti and SNMP:** Performance and system monitoring data exposed by the configured agent.
- **Windows Performance Monitor or a suitable extension:** Additional Windows and Active Directory performance counters.
- **Windows Event Log collection platform:** Successful logons, failed authentication attempts, account lockouts, and other security events.

Cacti is a useful graphing platform for infrastructure monitoring, but a complete Active Directory observability solution may require additional tools for event collection and security analysis.

**Project 07 completed — Active Directory Performance Visualization with Cacti.**

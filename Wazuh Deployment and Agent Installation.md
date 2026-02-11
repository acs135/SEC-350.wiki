## Purpose

This lab introduced Wazuh as a modern Security Information and Event Management (SIEM) platform. Unlike traditional syslog-based logging, Wazuh uses agents installed directly on endpoints to collect, normalize, and analyze security events. This journal documents the installation of the Wazuh server, deployment of a Linux agent on web01, and exploration of the agent directory structure.

---
# 1. Wazuh Server Installation
## Installation Command

The Wazuh all-in-one installation was performed on the designated Wazuh server using:

```bash
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```
### Notes:
- `-a` performs an all-in-one installation (manager, indexer, dashboard).
- `-i` bypasses minimum hardware requirements (2 CPU / 4GB RAM).
- The installation process takes several minutes.
- The installer generates a random admin password for dashboard access.

At completion, the installer displays:

    You can access the web interface https://<wazuh-dashboard-ip>
    User: admin
    Password: <generated password>

This dashboard was accessed from mgmt01 using a web browser over HTTPS.

---
# 2. Wazuh Architecture Overview

The single-node installation includes:

- Wazuh Manager (log analysis and rule engine)
- Wazuh Indexer (OpenSearch backend)
- Wazuh Dashboard (web UI)
- Filebeat (log shipping component)

Unlike syslog, Wazuh agents:
- Perform local log collection
- Apply rule processing
- Send structured data to the manager
- Enable richer security visibility

---
# 3. Agent Deployment on web01

## Agent Group Creation

Within the Wazuh dashboard:
- Navigated to **Groups**
- Created a new group named: `linux`

This allows centralized policy assignment for Linux endpoints.

---
## Deploying the Agent

From the Wazuh dashboard:
- Selected **Agents**
- Chose **Deploy new agent**
- Configuration selections:
  - OS: RedHat/CentOS
  - Version: CentOS 6 or higher (compatible with Rocky Linux)
  - Architecture: x86_64
  - Manager IP: 172.16.200.10
  - Platform: Linux

The dashboard generated the installation command for web01.

---
## Preparing web01

Before installing the agent, `chkconfig` was installed:

```bash
sudo dnf install chkconfig -y
```

Then the Wazuh-provided installation command was executed.

After installation, the agent was started:

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Verification:

```bash
sudo systemctl status wazuh-agent
```

Once started, the agent appeared in the Wazuh dashboard as **Active**.

---
# 4. Wazuh Agent Directory Structure

The Wazuh agent installs to `/var/ossec/`

This is the primary working directory for the agent.
## Key Subdirectories

```
/var/ossec/
    ├── bin/
    ├── etc/
    ├── logs/
    ├── queue/
    ├── ruleset/
    ├── active-response/
    ├── modules/
    └── stats/
```
### Important Components
### 1. etc/
Contains the main configuration file:

`/var/ossec/etc/ossec.conf`

This file defines:
- Log collection sources
- File integrity monitoring
- Rootkit detection
- Active response behavior
- Manager connection settings

---
### 2. logs/
Contains agent-side logs:

`/var/ossec/logs/ossec.log`

This log is useful for:
- Troubleshooting agent connectivity
- Diagnosing configuration errors
- Monitoring rule processing

---
### 3. queue/
Used for event buffering and communication with the manager.

If connectivity to the manager is temporarily lost, events may queue here before being forwarded.

---
### 4. ruleset/
Contains:
- Detection rules
- Decoders
- Correlation logic

These define how events are interpreted and categorized before being indexed.

---
# 5. Security Event Testing

To test agent-based detection:

From mgmt01:
- SSH attempted to web01 using an invalid user.
- This generated authentication failure events.

In the Wazuh dashboard:
- Navigated to **Security Events**
- Filtered by agent: web01
- Located the associated failed login event

Wazuh provided:
- Event classification
- Rule ID
- Severity level
- Decoded fields (source IP, user, service)

This demonstrates significantly richer context than raw syslog entries.

---
# 6. Observations

- Wazuh installation is streamlined but resource-intensive.
- Agent-based logging provides structured, rule-driven analysis.
- The `/var/ossec/` directory is well-organized and modular.
- Authentication failures are immediately categorized and severity-ranked.
- Compared to traditional syslog, Wazuh provides deeper visibility and automated classification.
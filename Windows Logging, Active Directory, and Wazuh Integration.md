## Purpose

This journal documents the configuration changes required to support Active Directory domain functionality and Windows logging using Wazuh. The lab required enabling domain join functionality between LAN and MGMT networks, configuring firewall rules for AD services, and overcoming challenges related to agent installation on restricted systems.

---
# 1. Firewall Changes for Active Directory (Domain Join)
## Overview

For wks1 (LAN) to join the domain hosted on mgmt02 (MGMT), multiple services must be allowed through the MGMT firewall. Active Directory relies on a wide range of ports across several protocols, making this one of the most complex firewall configurations in the lab.

---
## Required Ports for Domain Join
### TCP Ports
- 53 (DNS)
- 88 (Kerberos)
- 135 (RPC Endpoint Mapper)
- 139 (NetBIOS Session Service)
- 389 (LDAP)
- 445 (SMB/CIFS)
- 464 (Kerberos password change)
- 636 (LDAPS, optional)
- 3268 (Global Catalog)
- 3269 (Global Catalog SSL)
- 49152–65535 (Dynamic RPC range)
### UDP Ports
- 53 (DNS)
- 88 (Kerberos)
- 123 (NTP)
- 137 (NetBIOS Name Service)
- 138 (NetBIOS Datagram Service)

---
## VyOS Firewall Implementation

Instead of creating individual rules for each port, a **port-group** was used for scalability and readability.
### Example Port Group

```
set firewall group port-group AD-TCP port 53
set firewall group port-group AD-TCP port 88
set firewall group port-group AD-TCP port 135
set firewall group port-group AD-TCP port 139
set firewall group port-group AD-TCP port 389
set firewall group port-group AD-TCP port 445
set firewall group port-group AD-TCP port 464
set firewall group port-group AD-TCP port 3268
set firewall group port-group AD-TCP port 3269
```

Dynamic RPC ports were handled with a range:

`set firewall group port-group AD-TCP port 49152-65535`
### Firewall Rule (LAN → MGMT)

```
set firewall ipv4 name LAN-to-MGMT rule 60 action accept
set firewall ipv4 name LAN-to-MGMT rule 60 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 60 destination port-group AD-TCP
```

Equivalent UDP rules were also created.

---
## DHCP Considerations

For domain join to succeed, wks1 must use the domain controller (mgmt02) as its DNS server.

DHCP configuration was updated to provide:

- DNS Server: mgmt02 IP
- Domain Name: SEC-350.local

Without proper DNS resolution:
- Domain controller cannot be located
- Kerberos authentication fails
- Domain join will fail

---
## Reflection on AD Networking

The domain join process revealed how dependent Active Directory is on:
- DNS accuracy
- RPC communication
- Time synchronization (Kerberos)

Most failures were not due to AD itself but due to blocked ports or incorrect DNS configuration.

---
# 2. Wazuh Agent Installation Challenges (Windows Systems)
## Issue: MGMT Network Restrictions

Unlike LAN systems, mgmt02 does not have direct internet access. This prevented direct download of the Wazuh agent installer.

---
## Solution: Manual Transfer

Steps taken:

1. Download Wazuh agent installer on mgmt01 (which has internet access)
2. Transfer installer to mgmt02 using remmina directory sharing
3. Execute installation locally on mgmt02

This avoided modifying firewall rules to allow outbound internet access from MGMT.

---
## Installation Process (Windows)

- Ran the Wazuh agent installer on both:
  - wks1 (LAN)
  - mgmt02 (MGMT)
- Configured agent to point to Wazuh manager IP
- Started Wazuh service

Verification:
- Both agents appeared in Wazuh dashboard
- Status showed as **Active**

---
## Observations on Windows Logging

Wazuh integration with Windows provided:
- Authentication event visibility
- RDP session tracking
- Failed login detection with username fields
- Source IP tracking for remote logins

Compared to Linux syslog:
- Windows logs are more structured
- Event IDs provide consistent classification
- Wazuh decoders enhance readability significantly

---
# 3. Issues Encountered and Resolutions
### Issue 1: Domain Join Failing
- Cause: Missing firewall RPC ports
- Fix: Added required RPC ports

---
# 4. Summary

This lab highlighted the complexity of integrating Windows systems into a segmented network. Active Directory requires a wide range of open ports and strict DNS configuration, while Wazuh provides deep visibility into authentication and remote access events.

Key takeaways:
- AD is heavily dependent on DNS and RPC
- Firewall rules must account for both static and dynamic ports
- Port-groups in VyOS simplify large rule sets
- Restricted networks require alternative deployment strategies
- Wazuh significantly improves visibility into Windows security events
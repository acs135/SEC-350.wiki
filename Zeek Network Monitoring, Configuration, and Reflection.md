## Purpose

This lab focused on deploying Zeek (Bro) as a network monitoring and threat hunting tool. Unlike previous labs that focused on host-based logging (Wazuh), this lab introduced **network-based visibility** through packet capture and analysis. The work included configuring a dual-homed monitoring system, installing Zeek, processing PCAP files, and analyzing network logs for DNS, HTTP, SSH, and RDP activity.

---
# 1. Zeek System Configuration
## Dual Interface Setup (Netplan)

The Zeek system (mgmt01 → renamed to zeek-aidan) was configured with two interfaces:

- DMZ Interface: 172.16.50.6/29  
- MGMT Interface: 172.16.200.13/28  

---
## Connectivity

- Temporary firewall rules allowed Zeek to reach the internet
- NTP (UDP 123) was enabled for time synchronization

NTP verification:

`ntpq -p`

---
## Reflection

This setup reinforced that monitoring systems must have visibility into multiple network segments. Dual-homing allows Zeek to observe traffic across boundaries while still being managed securely.

---
# 2. Zeek Installation and Configuration
## Installation

Zeek was installed from the openSUSE repository:

``` bash
echo 'deb https://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null
sudo apt update
sudo apt install zeek-7.0
```

Installed location:

`/opt/zeek`

---
## node.cfg Configuration

The cluster configuration defined Zeek components:

- logger
- manager
- proxy
- workers (bound to interfaces)

``` nodecfg
#SEC-350
[logger]
type=logger
host=zeek-aidan
#
[manager]
type=manager
host=zeek-aidan
#
[proxy-1]
type=proxy
host=zeek-aidan
#
[worker-1]
type=worker
host=zeek-aidan
interface=ens18
#
[worker-2]
type=worker
host=zeek-aidan
interface=ens19
```

---
## networks.cfg

Defined monitored networks:

``` networkscfg
172.16.50.0/29  SEC350-DMZ
172.16.200.0/28 SEC350-MGMT
```

---
## JSON Logging and Rotation

Zeek was configured to:
- Output logs in JSON format (easier to parse)
- Rotate logs daily (86400 seconds)

---
## PATH Adjustment

Zeek binaries were added to root’s PATH:

`export PATH=$PATH:/opt/zeek/bin`

---
## Deployment

Configuration applied using:

`zeekctl deploy`

---
# 3. Traffic Capture and Processing

## Capture Method (edge01)

Because promiscuous mode was not enabled in Proxmox, traffic was captured on the lan interface using tcpdump:

`timeout 60 tcpdump -i eth1 -w /tmp/dns_capture.pcap`

---
## File Transfer

PCAP transferred to Zeek system:

```
sftp champuser@172.16.50.6
put dns_capture.pcap
```

---
## Processing PCAP with Zeek

`/opt/zeek/bin/zeek -C -r dns_capture.pcap policy/tuning/json-logs.zeek`

Generated logs included:
- dns.log
- http.log
- ssh.log
- rdp.log

---
## Reflection

This demonstrated that Zeek does not require live capture to be effective. Offline analysis is powerful and mirrors real-world forensic workflows.

---
# 4. Log Analysis

## DNS Logs (dns.log)
- Showed DNS queries from wks1
- Included queried domains and response IPs
## HTTP Logs (http.log)
- Captured web requests
- Limited visibility due to HTTPS encryption
## SSH Logs (ssh.log)
- Provided detailed session metadata:
  - Source/destination IPs
  - Authentication attempts
  - Protocol details
## RDP Logs (rdp.log)
- Identified remote desktop sessions
- Included connection metadata and endpoints

---
## Reflection

Zeek logs provided **network-level insight** that Wazuh could not:
- DNS behavior
- Connection patterns
- Protocol-level metadata

However, encrypted traffic limited visibility, highlighting the importance of combining:
- Network monitoring (Zeek)
- Host-based monitoring (Wazuh)

---
# 6. Overall Reflection

This lab demonstrated the importance of **network visibility** in security operations. While host-based tools like Wazuh provide deep insight into system activity, Zeek captures how systems communicate across the network.

Key takeaways:

- Network monitoring complements host-based logging
- Firewalls and routers are ideal capture points
- Encrypted traffic limits visibility without advanced techniques
- Offline packet analysis is a powerful forensic tool
- Accurate configuration is critical for meaningful data collection

The combination of Zeek and Wazuh creates a layered monitoring strategy:
- Zeek → network behavior and traffic patterns  
- Wazuh → host activity and security events  

Together, they provide a more complete picture of system and network security.
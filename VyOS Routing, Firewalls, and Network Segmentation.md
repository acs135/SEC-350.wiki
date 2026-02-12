## Overview

This week focused on building controlled, segmented network communication using VyOS firewalls and dynamic routing. The work included implementing zone-based firewall policies and debugging blocked traffic. This lab marked the transition from simple connectivity to controlled, policy-driven traffic management across WAN, DMZ, LAN, and MGMT networks.

---
# 1. Updating VyOS
## Purpose
Keeping VyOS updated ensures:
- Security patches are applied
- Firewall functionality remains stable
- Routing protocols operate correctly
- Compatibility with lab components (Wazuh, HTTP, SSH)
## Process
VyOS was updated using:

```
sudo apt update
sudo apt dist-upgrade -y
reboot now
```

After reboot:

`show version`
### Reflection
Updating VyOS reinforced that firewall behavior and routing functionality depend heavily on system integrity. Any unexplained routing or filtering issues must first rule out version inconsistencies.

---
# 2. Configuring RIP (Routing Information Protocol)
## Purpose
RIP was configured to dynamically advertise network routes between devices instead of relying solely on static routes.
## Basic Configuration

```
configure
set protocols rip interface ethX
set protocols rip network <network-address>
commit
save
```

Verification:

`show ip route`
## Reflection
RIP simplified route management between segments but also emphasized how routing and firewalling are separate concerns. Even when routes exist, firewalls can still block traffic. Connectivity depends on both layers functioning correctly.

---
# 3. Firewall Zones Creation (fw01)

## Purpose
Zone-based firewalling provides structured traffic control between:

- WAN
- DMZ
- LAN
## Zone Configuration

```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN

set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
```
## Reflection
Zones provide logical separation and simplify policy enforcement. Instead of creating per-interface rules, traffic is evaluated based on source and destination zones.

---
# 4. Firewall Rule Creation
## Default Drop and Logging

Initial firewall policies were created with:

```
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop

#Enable Logging
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-WAN default-log

#Assign firewalls to zones
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
```
### Key Concept:
Start secure (deny all), then explicitly allow required services.

---
## Allowing HTTP to web01

```
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
```
### Established Connections Back

```
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
```
## Reflection
The most important realization was that inbound access is only half the configuration. Return traffic must also be explicitly allowed. Without stateful rules, connections fail silently.

---
# 5. Debugging Firewall Blocks

Firewall logs were monitored using:

`tail -f /var/log/messages | grep DROP`

This allowed identification of:
- Source IP
- Destination IP
- Protocol
- Destination Port
- Firewall rule invoked
### Example Debug Case: Wazuh Blocked

Wazuh agent traffic (TCP 1514/1515) was initially blocked between DMZ and LAN.

Log analysis showed:

`PROTO=TCP DPT=1514`

Resolution:
- Allowed 1514/1515 in DMZ-to-LAN
- Allowed established traffic in LAN-to-DMZ
## Reflection
Firewall debugging required careful reading of logs. Observing SPT (source port) and DPT (destination port) clarified direction of traffic. Firewall troubleshooting is a methodical process of reading evidence, not guessing.

---
# 6. LAN-to-WAN and WAN-to-LAN Configuration

## LAN-to-WAN
Users required outbound browsing capability:

`set firewall ipv4 name LAN-to-WAN rule 1 action accept`

This allowed client-initiated outbound connections.
## WAN-to-LAN
Return traffic allowed only if established:

```
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state established
```
## Reflection
Allowing LAN-to-WAN traffic is necessary for usability but represents a major attack surface. This highlighted why enterprise networks use layered defenses such as proxies and endpoint security controls.

---
# 7. Configuring fw-mgmt

A second firewall (fw-mgmt) required:

Zones:
- LAN
- MGMT

Policies created:
- LAN-to-MGMT
- MGMT-to-LAN

Allowed services:
- 1514/1515 TCP (Wazuh)
- 443 TCP (Dashboard access)
- 22 TCP (SSH)

MGMT was allowed broad access to LAN and DMZ for administrative control.
## Reflection
Managing a second firewall required applying principles learned earlier without step-by-step guidance. This reinforced understanding of zone-based design and rule symmetry.

---
# 8. Exporting VyOS Configurations

To preserve week 4 progress:

```
show configuration
show configuration commands
```

Config files were exported for both:
- fw01
- fw-mgmt

Backing up configurations ensures:
- Disaster recovery capability
- Lab documentation completeness
- Configuration comparison over time

---
# 9. Overall Reflection

This week transitioned the network from "everything talks to everything" to a controlled, segmented, policy-driven architecture.

Key lessons:

- Routing does not equal access.
- Default-drop policies create security-first posture.
- Stateful rules are critical for functional bidirectional communication.
- Logs are the single most important troubleshooting tool.
- Firewalls must be tested iteratively after each rule addition.
- Segmentation requires careful planning across multiple firewalls.

The combination of RIP routing, zone-based firewalls, and Wazuh monitoring created a layered architecture:

Routing → Controls reachability  
Firewall → Controls access  
Wazuh → Monitors behavior  

This lab reinforced how modern network security depends on the integration of all three layers.
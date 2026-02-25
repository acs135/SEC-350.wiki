## Purpose

This journal documents the technical work completed in Lab 06, focusing on secure external access into a segmented network. The lab introduced destination NAT (port forwarding), jump box design, SSH key-based authentication, firewall hardening on VyOS, and Wazuh agent deployment on a DMZ system. These tasks demonstrate how to expose limited services to untrusted networks without revealing internal topology.

---
## 1. Netplan Configuration (Linux Networking)

Network configuration on Linux systems in this environment is managed using **Netplan**. Netplan provides declarative YAML-based network configuration and generates backend configuration for either systemd-networkd or NetworkManager.

This lab relied on previously configured static addressing for DMZ systems, including the jump box.

Example Netplan configuration structure:

```
network:
	version: 2
	renderer: networkd
	ethernets:
	    eth0:
	        addresses:
            - 172.16.50.4/29
	        gateway4: 172.16.50.1
	        nameservers:
            addresses:
            - 172.16.150.10
```

After editing Netplan files:

`sudo netplan apply`

---
## 2. Port Forwarding and Firewall Adjustments on VyOS
### Purpose of Port Forwarding

The DMZ network should not be directly routable from the WAN. Instead of exposing internal routes, **destination NAT (DNAT)** is used to forward specific ports from the firewall’s WAN interface to internal hosts.
### HTTP Port Forward (WAN → web01)

A NAT destination rule was created so that TCP port 80 traffic received on fw01’s WAN interface (eth0) is translated and forwarded to web01 on port 80.

Key concepts:
- Inbound interface: eth0 (WAN)
- Destination port: 80
- Translation address: web01
- Translation port: 80

Firewall rules were adjusted to allow:
- New inbound TCP/80 from WAN to DMZ
- Established traffic back out from DMZ to WAN

This allowed external clients to access the web service without knowing the DMZ network structure.

---
### SSH Port Forward (WAN → jump)

A second destination NAT rule was created to forward TCP/22 from fw01’s WAN interface to the jump box.

Additional firewall changes:
- WAN-to-DMZ firewall allows TCP/22 only to the jump host
- DMZ-to-WAN allows established and related traffic
- fw01 configured to listen for SSH **only on the LAN interface**, not globally

This ensured:
- VyOS itself was not exposed to SSH from the WAN
- SSH access was tightly scoped to the jump box only

---
## 3. Jump Box Creation and Hardening
### Jump Box Characteristics

- Network: DMZ
- IP Address: 172.16.50.4/29
- Hostname: jump-aidan
- Purpose: Controlled administrative entry point into the DMZ

The jump box acts as a choke point for remote administration. It is deliberately exposed but tightly monitored and restricted.

---
## 4. Creation of a Passwordless User on Jump

A dedicated unprivileged user was created for external access:

`aidan-jump`

Characteristics:
- No password authentication
- No sudo privileges
- SSH key-based access only

Steps:
1. Create user account
2. Create `.ssh` directory
3. Set correct permissions
4. Populate `authorized_keys` with the public key

This ensured SSH would accept the key and reject password authentication.

---
## 5. SSH Key-Based Access to the Jump Box
### Key Generation on rw01

A dedicated SSH keypair was generated on rw01 specifically for jump access:

`ssh-keygen -f ~/.ssh/jump_key`

A passphrase was added to protect the private key.
### Key Deployment
The public key was securely copied to the jump box and placed into:

`/home/aidan-jump/.ssh/authorized_keys`

Manual typing was avoided to prevent errors.
### SSH Access Test

`ssh -i ~/.ssh/jump_key aidan-jump@10.0.17.131`

This confirmed:
- Passwordless authentication
- Port forwarding through fw01
- Correct key usage

Any host key mismatch warnings were resolved by clearing `~/.ssh/known_hosts` on rw01, as the WAN IP previously belonged to VyOS.

---
## 6. Wazuh Agent Installation on Jump

To avoid opening DMZ-to-WAN access, the Wazuh agent package was:

1. Downloaded to mgmt01
2. Copied to jump via SCP
3. Installed locally on jump

After installation:
- The agent was registered with the Wazuh server
- The service was started and enabled
- Jump appeared as an active agent in the Wazuh dashboard

This ensured the jump box is continuously monitored for:
- Authentication attempts
- SSH activity
- System events

---
## Summary

This lab demonstrated how to securely expose limited administrative access without leaking internal routing information. Destination NAT replaced static routes, the jump box centralized external access, SSH keys eliminated password risk, and Wazuh provided visibility into a high-risk system. The result is a design that mirrors real-world enterprise access patterns while minimizing attack surface.

---
## Reflection

This lab tied together many concepts from earlier weeks and showed how fragile security can be if even one component is misconfigured. The jump box pattern, in particular, highlighted how organizations balance accessibility with risk. Exposing a single hardened entry point is far safer than exposing entire networks, but it demands discipline in firewall rules, authentication methods, and monitoring.  
  
The biggest lesson was that security architecture is about intent: hiding networks, limiting entry points, enforcing identity, and watching everything that matters. This lab felt less like an academic exercise and more like real operational security work.
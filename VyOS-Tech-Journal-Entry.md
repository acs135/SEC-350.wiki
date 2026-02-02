## Goal
Configure **fw01 (VyOS)** to connect and route between three networks:

- **SEC350-WAN** (outside / ISP network)
- **SEC350-DMZ** (server subnet)
- **SEC350-LAN** (internal subnet)

Document the core VyOS commands used in this lab:
- hostname
- interface descriptions
- interface IP addressing
- default route (gateway)
- DNS server
- NAT (masquerade) for DMZ → WAN
- DNS forwarding for DMZ clients

---

## VyOS Workflow
VyOS uses a commit-style config system. Changes are staged in config mode, then applied with commit, and made permanent with save.

Commands (workflow pattern):

    configure
    # make changes here
    commit
    save
    exit

Meaning:
- `configure` = enter config mode
- `commit` = apply changes to running config
- `save` = persist changes after reboot
- `exit` = leave config mode

---

## Interface Mapping
fw01 needs **three network adapters** mapped correctly:

- `eth0` → SEC350-WAN
- `eth1` → SEC350-DMZ
- `eth2` → SEC350-LAN

---

## 1) Set Hostname
Set the hostname so logs and prompts identify the host correctly (not `localhost`).

    configure
    set system host-name fw1-yourname
    commit
    save
    exit

---

## 2) Set Interface Descriptions
Always label interfaces so `show interfaces` is readable.

    configure
    set interfaces ethernet eth0 description SEC350-WAN
    set interfaces ethernet eth1 description SEC350-DMZ
    set interfaces ethernet eth2 description SEC350-LAN
    commit
    save
    exit

Verify:

    show interfaces

---

## 3) Assign Interface IP Addresses (Static)
Set interface addresses based on the IP Assignment Spreadsheet.

Command format:

    set interfaces ethernet ethX address IPADDRESS/MASK

Template:

    configure
    set interfaces ethernet eth0 address <YOUR_WAN_IP>/<WAN_MASK>
    set interfaces ethernet eth1 address <FW01_DMZ_IP>/<DMZ_MASK>
    set interfaces ethernet eth2 address <FW01_LAN_IP>/<LAN_MASK>
    commit
    save
    exit

Notes:
- DMZ is a **/29** (smaller than /24).

---

## 4) Default Gateway + DNS for fw01
The lab sets both the default gateway and DNS server to the SEC350 gateway firewall:

- Default gateway: `10.0.17.2`
- DNS server: `10.0.17.2`

Commands:

    configure
    set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
    set system name-server 10.0.17.2
    commit
    save
    exit

Validation:

    show ip route
    ping google.com

---

## 5) NAT (Masquerade) — DMZ → WAN
DMZ clients (web01/log01) cannot access the internet until fw01 translates DMZ source addresses outbound through WAN.

DMZ subnet: `172.16.50.0/29`  
Outbound interface: `eth0`

Commands:

    configure
    set nat source rule 10 description "NAT FROM DMZ to WAN"
    set nat source rule 10 outbound-interface name eth0
    set nat source rule 10 source address 172.16.50.0/29
    set nat source rule 10 translation address masquerade
    commit
    save
    exit

Verify NAT rule:

    show nat source rules

Expected behavior after NAT:
- DMZ hosts can ping external IPs (example: `8.8.8.8`)
- DNS hostname lookups may still fail until DNS forwarding is configured

---

## 6) DNS Forwarding (Allow DMZ Hostname Resolution)
The lab requires fw01 to forward DNS requests coming from the DMZ interface so DMZ hosts can resolve names like `google.com`.

Goal:
- fw01 listens for DNS queries on the DMZ interface IP
- fw01 forwards queries upstream to `10.0.17.2`

Template:

    configure
    set service dns forwarding listen-address <FW01_DMZ_IP>
    set service dns forwarding name-server 10.0.17.2
    commit
    save
    exit

Expected result (from DMZ hosts like web01/log01):
- `ping 8.8.8.8` succeeds (IP connectivity)
- `ping google.com` succeeds (DNS resolution now works)

---

## Useful “Show” Commands (Troubleshooting)
These were the main commands used to validate configuration:

    show configuration
    show interfaces
    show ip route
    show nat source rules

---

## Final Outcome
After completing the above steps, fw01 (VyOS) successfully provided:
- routing between WAN / DMZ / LAN
- a working default route to the internet
- NAT masquerade for the DMZ subnet
- DNS forwarding so DMZ hosts could resolve domain names (ex: `google.com`)

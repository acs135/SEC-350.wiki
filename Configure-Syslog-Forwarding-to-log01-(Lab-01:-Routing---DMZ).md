## Goal
Deliverable 10 requires taking notes on the configuration steps needed to set up:

- a **syslog server** on **log01**
- a **syslog client** on **web01**

In this lab, **log01** receives syslog traffic from **fw01** and **web01**.

---

## Part A — Configure Syslog Server (log01)
### 1) Allow syslog traffic through the firewall (UDP + TCP 514)
The lab instructions state that **log01 will be receiving syslog traffic** and we must allow **UDP and TCP port 514 permanently**. 

---

### 2) Ensure rsyslog is installed and running
The lab notes that **rsyslog may not be installed or running on log01** and if it is missing we must install it.

Check service status:
    systemctl status rsyslog

If missing, install it:
    dnf install rsyslog

---

### 3) Enable syslog reception on UDP 514 and TCP 514
The lab requires editing `/etc/rsyslog.conf` on log01 so it can receive syslog messages over **UDP 514** and **TCP 514**.

The lab specifically says to:
- modify `/etc/rsyslog.conf`
- **uncomment the appropriate lines** for UDP and TCP reception
- restart the rsyslog service

---

### 4) Restart rsyslog after changes
After uncommenting the UDP/TCP reception lines, restart rsyslog:

    systemctl restart rsyslog

---

## Part B — Configure Syslog Client (web01)
### 1) Ensure rsyslog is installed and running
The lab notes rsyslog may not be installed/running on web01. It suggests checking with systemctl and installing if needed.

Check:
    systemctl status rsyslog

If not installed:
    dnf install rsyslog

---

### 2) Create the sec350 rsyslog client config file

Create this file on web01:
- `/etc/rsyslog.d/sec350.conf`

Then restart rsyslog.

The lab explanation for the line includes:
- `user` = syslog facility
- `notice` = syslog priority
- `@` = UDP (and `@@` would mean TCP)
- `172.16.50.5` = Remote Syslog Server (log01)

So the forwarding line should send to log01 at `172.16.50.5` using UDP.

---

### 3) Restart rsyslog on web01
After creating `/etc/rsyslog.d/sec350.conf`, restart rsyslog:

    systemctl restart rsyslog

---

## Part C — Test Syslog Messaging (web01 → log01)
### 1) On log01, watch logs in real time
The lab says to tail the messages file on log01:

    tail -f /var/log/messages

---

### 2) On web01, send a test syslog message using logger
The lab says to use the `logger` utility on web01 to send a syslog message.

    logger "SEC350 syslog test message from web01"

Expected result:
- the test message appears on log01 in `/var/log/messages`

---

## Completion Check

- log01 is configured as an rsyslog server (receiving TCP/UDP 514)
- web01 is configured as an rsyslog client using `/etc/rsyslog.d/sec350.conf`
- a test message sent from web01 shows up in log01’s `/var/log/messages` using `tail -f`

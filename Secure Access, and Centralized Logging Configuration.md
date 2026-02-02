## Purpose
This journal entry documents authentication management and secure logging practices implemented during lab 2. It covers password management on VyOS, SSH key-based authentication, forwarding authentication (authpriv) events on Linux systems, enhanced rsyslog server/client configuration using drop-in files, and forwarding authentication events from VyOS to a remote syslog server. Reflections and difficulties encountered are included at the end.

---

## 1. Changing Passwords on VyOS

Changing default or exposed passwords is critical, especially on firewall and edge devices.

### Change a VyOS User Password
From configuration mode:

    configure
    set system login user <username> authentication plaintext-password <password>
    commit
    save
    exit

Changes take effect immediately after committing.

### Observation
VyOS does not follow traditional Linux password tools (`passwd`). All authentication changes must be done through the VyOS configuration system and committed to persist across reboots.

---

## 2. SSH Key-Based Authentication (mgmt01 → web01 / log01)

SSH key-based authentication improves security and eliminates password reuse.

### Generate SSH Key Pair on mgmt01

    ssh-keygen -t ed25519

Accept defaults unless a custom path or passphrase is required.

### Copy Public Key to Target System (web01 or log01)

    ssh-copy-id <user>@<target-ip>

Verify passwordless login:

    ssh <user>@<target-ip>

### Observation
Once key-based authentication is enabled, failed-password events may no longer appear unless an invalid user is used. This matters when testing authentication logging.

---

## 3. Logging authpriv Messages on Linux Systems

Authentication events are logged under the `authpriv` facility.

### Client-Side rsyslog Configuration (web01)
Edit the rsyslog client configuration file documented earlier in the Tech Journal:

    sudo nano /etc/rsyslog.conf

Ensure authpriv messages are forwarded to the log server:

    authpriv.*    @log01:514

Restart rsyslog:

    sudo systemctl restart rsyslog

### Important Warning
This configuration must exist on the client (web01), not the log server. Misplacing this entry can create a logging loop that rapidly fills disk space.

---

## 4. rsyslog Drop-In Configuration on log01

To avoid cluttering `/var/log/messages`, a custom drop-in configuration file is used.

### Drop-In File Location

    /etc/rsyslog.d/03-sec350.conf

### Purpose of the Drop-In File
- Segregates remote logs from local logs
- Dynamically creates directories and files based on:
  - Hostname
  - Date
  - Process name
- Associates UDP 514 input with a dedicated ruleset

### Applying the Configuration
After placing the file in `/etc/rsyslog.d/`, restart rsyslog:

    sudo systemctl restart rsyslog

### Verification
From web01, generate a test log entry:

    logger "SEC350 auth test message"

Confirm logs appear under:

    /var/log/remote-syslog/<hostname>/

---

## 5. Forwarding Authentication Events from VyOS to log01

VyOS supports remote syslog forwarding, including authentication messages.

### Configure Syslog on VyOS

    configure
    set system syslog host <log01-ip> facility auth level info
    commit
    save
    exit

### Generate Authentication Events
- Exit VyOS sessions repeatedly until re-authentication is required
- Intentionally enter an incorrect password at least once

### Verification on log01
Authentication events from fw01 should appear in the dynamically created remote log directory under `/var/log/remote-syslog/`.

### Observation
VyOS generates a high volume of authentication-related messages, many of which are low-value. These will likely need filtering or normalization at the SIEM level later.

---

## 6. Reflections and Difficulties

- The risk of creating logging loops with rsyslog is very real and easy to trigger
- SSH key-based authentication reduces visible auth failures, which impacts testing
- VyOS logging is functional but inflexible compared to standard Linux systems
- Drop-in rsyslog configurations are far cleaner and safer than editing the main config
- Centralized logging only works when timestamp fidelity and auth facilities are configured correctly at the source
## Purpose
Accurate timestamps in logs are critical for incident response, troubleshooting, and correlating events across multiple systems. When systems operate in different time zones or lack full timestamp precision (year, timezone offset, sub-second precision), building a reliable timeline becomes difficult. This journal documents how time settings and logging timestamps are handled on Xubuntu and Rocky Linux, and how logs can be enhanced to include higher-fidelity timestamp information.

---

## Why Timestamp Fidelity Matters
- Logs often span multiple systems and networks (LAN, DMZ, WAN)
- Syslog entries may omit:
  - Year
  - Time zone
  - Sub-second precision
- Without consistent timestamps, forensic timelines can be inaccurate or misleading

Improving timestamp fidelity ensures logs can be reliably ingested into a SIEM or centralized log server and correlated across hosts.

---

## Xubuntu (Ubuntu-based Linux)

### Time Configuration
Xubuntu uses systemd-timesyncd (or chrony) for time synchronization.

Check current time and timezone:

    timedatectl

Set the correct timezone:

    sudo timedatectl set-timezone America/New_York

Verify NTP synchronization:

    timedatectl status

---

### Enhancing Log Timestamps on Xubuntu
By default, rsyslog may use the traditional timestamp format, which omits the year and timezone offset.

Edit the main rsyslog configuration file:

    sudo nano /etc/rsyslog.conf

Comment out the traditional file format template if present:

    # $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

Commenting out this line forces rsyslog to use the modern RSYSLOG_FileFormat template, which includes:
- Full date including year
- Timezone offset
- Higher timestamp precision

Restart rsyslog to apply changes:

    sudo systemctl restart rsyslog

After restarting, new log entries will include enhanced timestamp fidelity suitable for centralized logging and analysis.

---

## Rocky Linux (RHEL-based Linux)

### Time Configuration
Rocky Linux uses chronyd by default for time synchronization.

Check system time and synchronization status:

    timedatectl
    chronyc tracking

Set the system timezone:

    sudo timedatectl set-timezone America/New_York

Ensure chrony is enabled and running:

    sudo systemctl enable --now chronyd

---

### Enhancing Log Timestamps on Rocky Linux
Rocky Linux uses rsyslog in a similar configuration to Ubuntu-based systems.

Edit the rsyslog configuration file:

    sudo nano /etc/rsyslog.conf

Disable the traditional timestamp template:

    # $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

Restart rsyslog:

    sudo systemctl restart rsyslog

After this change, Rocky Linux logs will include timezone-aware, year-inclusive timestamps.

---

## Best Practices Observed
- Always synchronize system clocks using NTP (chrony or systemd-timesyncd)
- Use consistent timezones across systems where possible
- Improve timestamp fidelity at the log source before forwarding
- Allow the centralized log server or SIEM to perform final normalization

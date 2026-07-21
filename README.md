# LibreNMS Docker Monitoring Lab

A self-hosted LibreNMS deployment running in Docker, used to monitor a live device over SNMP, track real performance data, and configure and trigger an alert end to end.

## Overview

Instead of just reading about network monitoring tools, I deployed LibreNMS myself using the official Docker Compose setup, pointed it at a live device, debugged SNMP visibility issues until real performance data was flowing, and built an alert rule that I triggered and watched recover.

## Environment

- Windows 11 with WSL2 (Ubuntu)
- Docker Desktop
- LibreNMS official Docker Compose configuration (`librenms/docker`, `examples/compose`)
- Net-SNMP (`snmpd`) running on the WSL2 host as the monitored device

## What I Did

### 1. Deployed the stack

Cloned the official LibreNMS Docker repository and used the `examples/compose` configuration as the base.

![Cloning LibreNMS in WSL](screenshots/cloning_Librenms_in_WSL.png)

Brought the full stack up with `docker compose up -d`, deploying 7 containers: `librenms`, `librenms_db`, `librenms_redis`, `librenms_msmtpd`, `librenms_syslogng`, `librenms_snmptrapd`, and `librenms_dispatcher`.

![Pulling images and starting containers](screenshots/Pulling_Images.png)

![Docker Desktop containers view](screenshots/Docker_Container.png)

![Docker Desktop images view](screenshots/Librenms_DB_and_Images.png)

### 2. Added and confirmed the monitored device

Added a live device (the WSL2 host) to LibreNMS over SNMP and confirmed it was discovered correctly, with OS, hardware, uptime, and IP all populated automatically.

#![Devices list view](screenshots/WSL2-Ubuntu_host_device_172.28.165.228.png)

![Devices list view](screenshots/WSL2-Ubuntu_host_device_172.28.165.228.png)

![Device overview](screenshots/WSL2_host_device_overview.png)

### 3. Debugged CPU and memory graphs showing no data

Availability and basic system info worked immediately, but CPU and memory graphs came back empty, even though SNMP was reachable.

![Error Drawing Graph: No Processors](screenshots/Error_message-_graph_not_showing_cpu_and_memory.png)

Traced it through three layers before it was fully fixed:

1. **snmpd was bound to localhost only.** The default `agentaddress 127.0.0.1,[::1]` in `snmpd.conf` meant nothing outside the host, including the Docker container, could reach it. Removed the restriction so it listens on all interfaces.
2. **The systemd service was starting snmpd with a restricted module list.** The `ExecStart` line included `-I -smux,mteTrigger,mteTriggerConf`, which limits snmpd to only those modules and excludes the one that reports CPU and load. Fixed with a systemd override (`systemctl edit snmpd`) rather than editing the package-managed unit file directly.
3. **The SNMP view itself was scoped too narrowly.** The `public` community was restricted to a `systemonly` view covering only basic system and host-resource OIDs, blocking the UCD-SNMP-MIB branch (`.1.3.6.1.4.1.2021`) entirely, even with the module loaded and reachable. Added that OID branch to the view.

Verified each layer independently with `snmpwalk` before touching LibreNMS, so I knew whether a fix was a host-side problem or a LibreNMS-side problem before making changes.

![CPU graph with real data](screenshots/graph_showing_cpu__fixed_.png)

![Memory graph with real data](screenshots/graph_showing_memory_usage__fixed_.png)

### 4. Built and tested an alert rule

Created an alert rule, `Device Down (SNMP unreachable)`, with Critical severity and recovery alerts enabled.

![Alert rule configuration](screenshots/creating_alert_rule.png)

Triggered it intentionally by stopping the `snmpd` service and forcing an immediate poll.

![Stopping snmpd and forcing a poll to trigger the alert](screenshots/stoped_snmp_and_start_new_poll_to_trigger_alert.png)

![Alert Log showing the alert fired as Critical](screenshots/alert_triggered.png)

Restarted `snmpd` and forced another poll, confirming recovery.

![Restarting snmpd to resolve the alert](screenshots/restarted_snmp_to_fix_alert.png)

![Alert Log showing the alert recovered](screenshots/alert_fixed.png)

## Result

A working monitoring stack that discovers a device, polls it over SNMP, graphs real CPU and memory data, and runs a functioning alert rule that fires on device down and clears automatically on recovery, the detect-alert-respond loop a NOC dashboard runs continuously.

## Why This Project

Monitoring tools are only useful if you know how to read what they're telling you, and how to fix them when they aren't. This lab covered the full loop: standing up the stack, onboarding a device, debugging why metrics weren't populating, configuring alerting logic, and confirming that logic actually works by triggering and resolving a real alert.

# The Central Nervous System - SIEM Lab

## Overview
This repository contains the attack timeline reconstruction for the SIEM lab. The objective was to ingest raw system logs, identify malicious activity, and document the stages of an attack.

## Findings
The investigation into the provided log data identified the following security events:

| Phase | Timestamp | Source IP | Event Type | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Initial Access** | 2026-04-30T10:18:02 | 198.51.100.44 | Web Server | Failed Login (Admin) |
| **Lateral Movement** | 2026-04-30T10:25:02 | 10.0.5.15 | Windows Security | Privilege Escalation to Domain Admin |
| **Exfiltration** | 2026-04-30T10:45:00 | 10.0.5.15 | Firewall | 4.5 GB Outbound Transfer |

## Artifacts
* `attack_timeline.csv`: Detailed reconstruction of the incident.

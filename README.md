# KQL-Threat-Hunting
Threat hunting and detection engineering using Microsoft Sentinel, Defender XDR, KQL, and MITRE ATT&amp;CK.

# KQL Threat Hunting & Detection Engineering
[![KQL Validation](https://github.com/baaqee03-ops/KQL-Threat-Hunting/actions/workflows/kql-validation.yml/badge.svg?branch=main)](https://github.com/baaqee03-ops/KQL-Threat-Hunting/actions/workflows/kql-validation.yml)

![KQL](https://img.shields.io/badge/Language-KQL-blue)
![Sentinel](https://img.shields.io/badge/Microsoft-Sentinel-blue)
![Defender](https://img.shields.io/badge/Microsoft-Defender_XDR-green)

## Project Overview

This repository contains Kusto Query Language (KQL)
queries designed for proactive threat hunting, security
monitoring, incident investigation, and detection
engineering.

## Objectives

- Identify suspicious authentication activity.
- Investigate potentially compromised accounts.
- Detect suspicious endpoint processes.
- Identify potential lateral movement.
- Map detections to MITRE ATT&CK techniques.
- Improve security monitoring and incident response.

## Technologies Used

- Microsoft Sentinel
- Microsoft Defender XDR
- Microsoft Entra ID
- Kusto Query Language (KQL)
- MITRE ATT&CK

## Threat Hunting Queries

| Detection | MITRE ATT&CK |
|---|---|
| Multiple failed logins | T1110 |
| Potential password spraying | T1110.003 |
| Suspicious PowerShell | T1059.001 |
| Remote desktop activity | T1021.001 |

## Disclaimer

This project is intended for defensive cybersecurity,
authorized threat hunting, and educational purposes.

Queries require testing and tuning before production use.

## Author

baaqee03-ops

Cybersecurity Engineer | CompTIA Security+ | USMC Veteran



# Security Monitoring: Wazuh SIEM Fleet-Wide Detection Pipeline

Centralized threat detection and alerting across the entire Alliance Fleet, with real-time alerts routed to Discord.

## Overview

Wazuh runs as an all-in-one deployment (manager + indexer + dashboard) in a container on Node-C (Gozanti Cruiser). More than 20 agents across the four Proxmox hosts, the VMs, the containers, and the three Raspberry Pis ship security events to the manager, which evaluates them against built-in and custom detection rules. Alerts go to an n8n workflow, which posts to Discord with severity colors.

| Component | Location | Purpose |
|-----------|----------|---------|
| Wazuh manager, indexer, dashboard | Node-C | Rule evaluation, alerts, search |
| Wazuh agents (20+) | Nodes, VMs, containers, Pis, Windows | Log collection, file integrity, rootcheck |
| n8n workflow | Node-B | Threshold, formatting, routing |
| holonet MCP gateway | Node-A | Read-only Wazuh queries for the AI agents |

## Tuning

High-level alerts fell from about 2,400 a day to about 540 once file integrity checks stopped comparing inodes on the Raspberry Pi boot partitions, which was most of the volume. The Discord threshold was then raised, because most of what was left at the old level was not worth reading.

## Key Constraints

- **Single point of failure**: Wazuh Manager on Node-C has no clustering or hot standby
- **Rootcheck false positives**: LXC `/dev/.lxc/*` paths trigger rule 510 on every container scan
- **Threshold is a judgment call**: lower-severity events are only visible in the dashboard
- **The first Discord integration needed a patch**: see IMPLEMENTATION section 5
- **Manual install failed**: Debian 13 dependency conflicts required pivot to the community automation script

## Documentation

Read in order:

1. **[PROBLEM](PROBLEM.md)**  What was broken before Wazuh: zero centralized logging, blind spots exposed by the VFIO lockup incident, and why a single operator needs automated detection.
2. **[TRADEOFFS](TRADEOFFS.md)**  Why Wazuh over Splunk/ELK/cloud SIEM, rootcheck noise reality, Node-C SPOF, the seven-hour manual install lesson, and when to reconsider.
3. **[IMPLEMENTATION](IMPLEMENTATION.md)**  How it was built: architecture, agent enrollment, ossec.conf integration block, the slack.py fix, Discord pipeline setup, and test procedures.

## Related Projects

- **[AI Platform](../ai-platform/)**: Tantive-III GPU inference stack with VFIO passthrough
- **[Identity & Access](../identity-access/)**: Authentik SSO for 11 applications

## Incident writeups

- [Wazuh SIEM Deployment on Debian 13](https://github.com/timanlemvo/technical-writeups/tree/main/wazuh-deployment-on-debian13)
- [Wazuh Integration Failures That Gave No Useful Error](https://github.com/timanlemvo/technical-writeups/tree/main/wazuh-api-401-and-silent-rule-failures)

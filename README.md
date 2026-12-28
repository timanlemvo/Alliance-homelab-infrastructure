# Proxmox Homelab: Cloud, Security & Platform Engineering Lab

Infrastructure running 30+ services across a 4-node Proxmox cluster and a 3-node K3s (Kubernetes) cluster on Raspberry Pi, with centralized identity, security monitoring, full-stack observability, GPU-accelerated AI workloads, read-only AI agents behind an MCP gateway, and hybrid Active Directory with Entra Connect sync.

---

## Overview

This is a working simulation of enterprise infrastructure, built by applying lessons from 10+ years in IT, including Team Liquid, Stagwell, and CAA. Every design decision (VLAN segmentation, centralized identity, observability pipelines, threat detection, hybrid identity) follows standards implemented professionally.

`Linux Administration` `Proxmox VE Clustering` `Kubernetes (K3s)` `Active Directory` `Hybrid Identity (Entra Connect)` `VLAN Segmentation` `Firewall Policy` `SIEM/XDR (Wazuh)` `SSO/IAM (Authentik)` `Observability (Telegraf → InfluxDB → Grafana)` `Remote Access (Tailscale)` `Secrets Management (Infisical)` `MCP Gateway` `GPU Passthrough (VFIO/IOMMU)` `Reverse Proxy & TLS` `Threat Detection & Response` `Incident Forensics` `Infrastructure Documentation`

---

## Architecture

```mermaid
flowchart TB
  NET[Internet] --> CF[Cloudflare edge]
  CF --> CFD
  subgraph PVE[Proxmox VE cluster: 4 nodes, 4-vote quorum]
    subgraph A[Node-A Millennium Falcon: AI, agents, DFIR]
      A1[Tantive-III: Ollama, OpenWebUI, AnythingLLM, ComfyUI]
      A2[L3-37: Hermes agent]
      A3[holonet: MCP gateway]
      A4[Canto-Bight, MaxRebo, Raddus, Scimitar]
    end
    subgraph B[Node-B CR90 Corvette: identity, secrets, data]
      B1[Home One: Authentik, Portainer, PostgreSQL, Samba]
      B2[Phoenix-Nest: n8n, Vaultwarden, Homepage, Umami]
      B3[Infisical, InfluxDB, Grafana, Uptime Kuma]
      B4[Komodo, Semaphore, Fleet DM, Kavita, RustDesk]
    end
    subgraph C[Node-C Gozanti Cruiser: network edge, security]
      CFD[Watchtower: cloudflared in the DMZ] --> C1[Nginx Proxy Manager]
      C2[AdGuard Home]
      C3[Wazuh SIEM]
      C4[Fulcrum: AP-5, K-2SO]
      C5[Vikunja]
    end
    subgraph D[Node-D GR-75 Transport: directory, docs, home]
      D1[ALLIANCE-DC01: AD DS, Entra Connect]
      D2[Yavin-IV: BookStack, Gitea, NetBox]
      D3[Coruscant: Outline]
      D4[Home Assistant]
    end
  end
  subgraph GS[Ghost Squadron: 3-node K3s on Raspberry Pi 4B]
    G1[Secondary AdGuard, Uptime Kuma, Grafana, VictoriaMetrics]
  end
  A2 --> C1
  C4 --> C1
  C1 --> A3
  A3 -->|read-only| C3
  D1 -->|Password Hash Sync| ENTRA[Microsoft Entra ID]
```

**[Live architecture page](https://timanlemvo.github.io/Alliance-homelab-infrastructure/)**

Addresses, ports, and individual firewall rules are left out of this repo on purpose. Where a config needs one, it shows a placeholder such as `AUTHENTIK_IP` or `SERVICES_SUBNET`.

### Hardware Specifications

| Node | Codename | Processor | Memory | Storage | Special Hardware |
|------|----------|-----------|--------|---------|------------------|
| Node-A | Millennium Falcon | Intel Core Ultra 9 285 | 64GB DDR5-6400 | 2x 1TB NVMe | RTX 4000 SFF Ada 20GB (VFIO passthrough) |
| Node-B | CR90 Corvette | AMD Ryzen 7 PRO 8700GE | 64GB DDR5-4800 ECC | 2x 1TB NVMe + USB backup disks | Local backup target (ext-backup NFS), identity and data services |
| Node-C | Gozanti Cruiser | Intel Core i7-7700T | 32GB DDR4-2133 | 1TB NVMe + 1TB SATA | Dual NIC bonded active-backup (I219-LM primary, RTL8125 standby) |
| Node-D | GR-75 Transport | Intel Core i5-6500T | 24GB DDR4 | 1TB NVMe + 2TB SATA | Micro form factor, low power, fourth quorum vote |
| Ghost Squadron (x3) | Phantom, Gauntlet, Nightbrother | Broadcom BCM2711 (Cortex-A72) | 2GB LPDDR4 each | 128GB SanDisk High Endurance microSD | Raspberry Pi 4B, K3s servers on VLAN 60 |

Each node has a defined role. Node-A carries the GPU, the AI agents, and the forensics VMs. Node-B holds identity, secrets, data, and the Docker control plane, plus the local backup target. Node-C is the network edge: DNS, the reverse proxy, the tunnel, and the SIEM. That makes it the availability keystone and the reason Ghost Squadron exists. Node-D runs the domain controller, the documentation stack, and Home Assistant, and its fourth quorum vote makes rolling maintenance easier.

Ghost Squadron is a separate three-node K3s cluster on its own network segment, its own orchestrator, and its own hardware, so its copies of DNS and monitoring stay up when a Proxmox node does not. See [Ghost Squadron](projects/ghost-squadron/).

---

## Network Architecture

### Segments

| VLAN | Codename | Name | Purpose |
|------|----------|------|---------|
| 1 | Tatooine | Management | Hypervisors, DNS, reverse proxy, domain controller |
| 20 | Naboo | Services | Application workloads |
| 30 | Mustafar | IoT | Smart home, controlled locally, no internet by default |
| 40 | Scarif | DMZ | One host: the Cloudflare Tunnel connector |
| 50 | Bot-Net | Security sandbox | AI agents, limited to a named allowlist |
| 60 | Endor | Ghost Squadron | K3s cluster, default-deny toward the fleet |
| 70 | | Guest | Internet only, isolated, rate limited |
| 80 | | DFIR | Forensics VMs, kept off every other network |

Design rules:

- The DMZ holds only the tunnel connector. It has one path inward, to the reverse proxy, and no Docker management socket.
- Agents live on their own segment and read fleet data through a gateway, not from the sources directly.
- IoT devices are controlled locally by Home Assistant. Internet access is a short exception list.
- Forensics VMs reach the evidence store, DNS, and the internet. Nothing else reaches them.

### Network Hardware

| Device | Model | Role |
|--------|-------|------|
| Gateway/Firewall | UniFi Dream Machine | Routing, inter-VLAN firewall, VLAN management, threat management |
| Switch | UniFi US-8-150W | PoE managed switch, VLAN trunking to all nodes |
| WiFi AP | UniFi AC HD | Wireless connectivity |

Previously ran OPNsense as a dedicated firewall, but persistent issues with the ISP modem releasing IP addresses during the dual-gateway setup led to reliability problems. Consolidated to the UniFi Dream Machine as the single gateway/firewall. The tradeoff is less granular firewall API access.

### Traffic Flow: External Request

```
Internet
  │
  ▼
Cloudflare edge
  │
  ▼
cloudflared (DMZ, outbound-only tunnel)
  │
  ▼
Nginx Proxy Manager (TLS termination)
  │
  ▼
Umami analytics
```

Only the analytics endpoint is published. Everything else is internal: AdGuard answers the internal names with the reverse proxy, so TLS terminates the same way for every client on the LAN.

### Remote Access: Tailscale

Administration goes over Tailscale. Two nodes act as subnet routers, so losing one does not cut remote access, and no management interface is exposed to the internet.

---

## Security Stack

```
Layer 1  - PERIMETER:    UniFi Dream Machine firewall and threat management
Layer 2  - NETWORK:      8 VLANs with inter-VLAN firewall policy
Layer 3  - ACCESS:       Tailscale (admin), Cloudflare Tunnel (one public hostname)
Layer 4  - IDENTITY:     Authentik SSO for 11 applications, TOTP on admin accounts
Layer 5  - INGRESS:      Nginx Proxy Manager (TLS termination)
Layer 6  - DNS:          AdGuard filtering, second resolver on separate hardware
Layer 7  - SECRETS:      Infisical (machine identities) and Vaultwarden
Layer 8  - DETECTION:    Wazuh SIEM/XDR (20+ agents, FIM, custom rules)
Layer 9  - ALERTING:     n8n, Grafana, and Uptime Kuma to Discord
Layer 10 - MONITORING:   Telegraf, InfluxDB, Grafana, Beszel, Uptime Kuma
```

---

## Implemented Capabilities

### Hybrid Active Directory & Identity

**Stack:** Windows Server 2022 (AD DS) → Entra Connect → Microsoft Entra ID (Password Hash Sync)

Domain controller (`ALLIANCE-DC01`) built from scratch on Node-A, then migrated to Node-B and, in October 2026, to Node-D as the fleet was rebalanced. Forest `alliance.lab` with full OU structure, cascading GPO inheritance, and break/fix scenario testing. Entra Connect configured with Password Hash Sync syncing identities to an existing Azure tenant, closing the on-prem to cloud identity loop. Domain-joined Windows 11 Pro workstation (Canto-Bight) used for end-to-end GPO validation. Includes a full troubleshooting arc: Server Core vs Desktop Experience root cause diagnosis, VM rebuild decision, cross-VLAN domain join DNS fix, and Proxmox migration CD/DVD blocker resolution.

[Active Directory Hybrid Identity Lab →](projects/active-directory-lab/)

### Security Monitoring & Threat Detection

**Stack:** Wazuh SIEM/XDR (20+ agents) → n8n → Discord alerting

Wazuh deployed with log aggregation, file integrity monitoring, and rule-based threat detection across the cluster. n8n processes Wazuh webhooks and pushes alerts to Discord. Fixing one source of file integrity noise cut high-level alerts from about 2,400 a day to about 540. An earlier version blocked IPs automatically through the OPNsense API. That was not rebuilt for UniFi, so response is manual today.

[SIEM Automation Pipeline →](projects/security-monitoring/)

### Identity & Access Management

**Stack:** Authentik → OIDC (Beszel, BookStack, Gitea, Grafana, Komodo, NetBox, Outline, Portainer, Proxmox, Semaphore) and SAML (Fleet DM)

Single sign-on for 11 applications, counted app by app. Each provider has one strict redirect URI on the application's own hostname, except Proxmox, which covers the four nodes. The local fallback logins were each tested and dated, because an untested break-glass account is a guess.

[Identity Platform →](projects/identity-access/)

### Full-Stack Observability

**Stack:** Telegraf → InfluxDB 2.x (Flux) → Grafana → Discord alerts

10-second metric granularity across the fleet. This pipeline was the sole reason a hard lockup root cause analysis was possible when all local logs were destroyed by `log2ram`.

[Observability →](projects/observability/) · [VFIO Lockup Forensics →](https://github.com/timanlemvo/technical-writeups/tree/main/proxmox-vfio-lockup-forensics)

### Network Segmentation

**Stack:** UniFi Dream Machine + 8 VLANs

Management, Services, IoT, DMZ, Bot-Net, Endor (K3s), Guest, and DFIR. IoT devices cannot reach infrastructure, and the DMZ holds only the tunnel connector. A policy cleanup in November 2026 cut the rule table from 250 entries to 148 after checking hit counts.

[Network Segmentation and Edge →](projects/network-segmentation/)

### GPU-Accelerated AI/ML Platform

**Stack:** Ollama + ComfyUI + AnythingLLM, RTX 4000 Ada via VFIO passthrough

Local LLM inference with no external API dependency, and a RAG pipeline for querying documents. After a request flood drove the GPU to 91C, three protections went in: a temperature watchdog, a single-request circuit breaker, and a hardware power cap. Each was tested by making it fire.

[GPU AI Platform →](projects/ai-platform/)

### Container Orchestration: Ghost Squadron (K3s)

**Stack:** K3s (3 servers, embedded etcd) on Raspberry Pi 4B, Ubuntu Server 26.04 LTS, VLAN 60

A three-node high-availability K3s cluster built as a resilience layer for the Proxmox fleet. All three nodes run the control plane, etcd, and workloads, and the cluster tolerates the loss of one. It runs a second AdGuard, Uptime Kuma, Grafana, and VictoriaMetrics, exposed through MetalLB, with Beszel and Wazuh agents on every node.

[Ghost Squadron →](projects/ghost-squadron/)

### AI Agents and MCP Gateway

**Stack:** Hermes Agent, ZeroClaw, MCPJungle, Ollama, Infisical, Komodo

Two agents run on local models. L3-37 coordinates and AP-5 answers alert questions. Both read live Wazuh data through holonet, a self-hosted MCP gateway that uses a read-only account at the source. The gateway grants access per server, not per tool, so the read-only account is the real write protection. Agents have no write actions, and that stays true until approval lives somewhere a model cannot complete it.

[AI Agents and MCP Gateway →](projects/agent-platform/)

### Automation & Orchestration

**Stack:** Komodo, Portainer, n8n, Semaphore, Infisical, Diun

Komodo owns every new Docker stack and Portainer keeps the older ones, with one owner per stack. Stacks get their environment from Infisical at deploy time, one project and one machine identity each. Diun reports image updates and never applies them.

[Docker Control Plane and Secrets →](projects/docker-secrets-platform/)

---

## Projects

| Project | Problem Solved | Tech | Evidence |
|---------|----------------|------|----------|
| [Active Directory Hybrid Identity Lab](projects/active-directory-lab/) | No on-prem AD or hybrid identity in the fleet | Windows Server 2022, AD DS, GPO, Entra Connect, PHS | Domain controller, cascading GPOs, domain-joined Win11 workstation, Azure sync |
| [Identity Platform](projects/identity-access/) | Password sprawl | Authentik OIDC/SAML | 11 applications on SSO, strict redirects, tested break-glass logins |
| [SIEM Pipeline](projects/security-monitoring/) | Manual threat monitoring doesn't scale | Wazuh + n8n + Discord | Automated detection and alerting, alert noise cut by about 78% |
| [Ghost Squadron (K3s)](projects/ghost-squadron/) | DNS, alerting, and monitoring each depend on a single Proxmox node | K3s, embedded etcd, MetalLB, Raspberry Pi 4B, UniFi VLANs | 3-node HA control plane, secondary DNS and monitoring running, firewall policy tested from every node |
| [GPU AI Platform](projects/ai-platform/) | Local LLM inference | Ollama + RTX 4000 Ada | On-device inference, RAG pipeline, tested thermal protection |
| [AI Agents and MCP Gateway](projects/agent-platform/) | An agent that overloaded shared hardware and reported work it had not done | Hermes, ZeroClaw, MCPJungle, Wazuh MCP, Ollama | Two agents reading live SIEM data through a read-only gateway |
| [Docker Control Plane and Secrets](projects/docker-secrets-platform/) | Scattered containers, plaintext credentials | Komodo, Infisical, Diun, Fleet DM | 11 hosts, one machine identity per stack, SSO on the new services |
| [Network Segmentation and Edge](projects/network-segmentation/) | Too much trust between networks, rule drift | UniFi, Cloudflare Tunnel, NPM, Tailscale | 8 segments, one public hostname, policy table cut from 250 to 148 |
| [Backup and Recovery](projects/backup-recovery/) | Backups that looked complete and were not | vzdump, PostgreSQL dumps, NFS, Azure Blob | Nightly jobs on 4 nodes, container restore proven |
| [Observability](projects/observability/) | A crash that left no local evidence | Telegraf, InfluxDB, Grafana, Beszel, Uptime Kuma | 10-second metrics, second monitoring set on separate hardware |
| [DFIR Lab](projects/dfir-lab/) | No safe place to examine drives or suspicious files | Tsurugi, ArchStrike, Autopsy, The Sleuth Kit | Isolated segment, evidence read-only to the analysis VMs |
| [Fleet Codex](projects/fleet-codex/) | Documentation drift | BookStack, Gitea, n8n, NetBox | One commit per night, with a watchdog on its age |
| [Job Radar](projects/job-radar/) | Manual job searching across multiple platforms | n8n, LinkedIn API, Indeed API, 3+ APIs, Discord embeds | Automated job discovery pipeline with deduplication and real-time Discord delivery |
| [BD-1 Discord Assistant (archived)](projects/bd1-job-tracker/) | Fragmented tooling for job search, cert study, and project tracking | BD-1 bot, PostgreSQL, AnythingLLM, n8n, Discord | Feature module expanding BD-1 with project tracking, cert study commands, and job search integration |
| [VFIO Lockup Forensics](https://github.com/timanlemvo/technical-writeups/tree/main/proxmox-vfio-lockup-forensics) | Silent host crash, zero local logs | Telegraf + InfluxDB + Flux | Root cause found via external telemetry alone |

---

## Incident Response

### [Diagnosing a Silent Hard Lockup on a Proxmox VFIO Node](https://github.com/timanlemvo/technical-writeups/tree/main/proxmox-vfio-lockup-forensics)

Node-A (Millennium Falcon) suffered a complete hard lockup with zero local crash artifacts. No kernel panic, no pstore dump, no journal entries. `log2ram` held all logs in RAM and the instantaneous failure prevented a sync to disk. By pivoting to external Telegraf metrics in InfluxDB, a second-by-second timeline was reconstructed using Flux queries. Every software cause was eliminated (CPU idle at 99.8%, memory at 7.4%, zero network errors), and the failure was traced to a PCIe bus stall from the NVIDIA GPU under VFIO passthrough. Kernel mitigations applied (`pcie_aspm=off`, `pci=noaer`), `log2ram` disabled, node stable since.

---

## Enterprise Mapping

| Homelab Capability | Enterprise Equivalent | Role Relevance |
|-------------------|----------------------|----------------|
| AD DS + Entra Connect + GPO | On-prem AD synced to Entra ID | Cloud Engineer, IAM Engineer, Sysadmin |
| Authentik SSO + MFA | Okta / Entra ID / Ping | Identity Engineer, Security |
| Wazuh SIEM + n8n alerting | Splunk / Sentinel / QRadar | Security Engineer, SOC |
| Grafana + Telegraf + InfluxDB | Datadog / New Relic / Prometheus | SRE, Platform Engineering |
| VLAN segmentation + UDM firewall | Cisco / Palo Alto / Fortinet | Network Engineer, Cloud Security |
| Proxmox 4-node cluster | VMware / Hyper-V / Nutanix | Systems Engineer, Virtualization |
| K3s HA cluster (embedded etcd) | AKS / EKS / GKE | Cloud Engineer, DevOps, Platform Engineering |
| Ollama + GPU passthrough | SageMaker / ML Platform | MLOps, AI Infrastructure |
| Infisical machine identities | Azure Key Vault + managed identity | Cloud Engineer, DevOps |
| Tailscale | Zscaler / Entra Private Access | Cloud Security, Zero Trust |
| Incident forensics writeup | Production postmortem | SRE, Incident Response |

---

## Current State & Roadmap

### Running

- 4-node Proxmox VE 9 cluster with corosync quorum, and a 3-node K3s cluster on separate hardware
- 8 network segments, with one public hostname behind a Cloudflare Tunnel
- Authentik SSO for 11 applications, with tested local fallbacks
- Active Directory (ALLIANCE-DC01) synced to Entra ID with Password Hash Sync
- Infisical for service secrets, Vaultwarden for people
- Wazuh SIEM with 20+ agents, FIM, and a custom ruleset
- Telegraf, InfluxDB, Grafana, Beszel, and Uptime Kuma
- Komodo as the Docker control plane, alongside Portainer for older stacks
- GPU inference with three tested layers of thermal protection
- L3-37 and AP-5 agents reading through the holonet MCP gateway
- Nightly vzdump backups on all four nodes, with a restore proven end to end
- Fleet DM, Semaphore, Kavita, Outline, Garage, Vikunja, Umami, AzuraCast, RustDesk, Homepage, Home Assistant

### In progress

- AZ-104 certification prep
- Proven DNS failover between the two resolvers
- Network and access hardening
- DFIR lab on its dedicated segment

### Planned

| Initiative | Why |
|-----------|-----|
| Host firewall phase | Limit traffic between guests on the same segment, which the gateway cannot see |
| Proxmox Backup Server | Deduplicated, incremental backups |
| Grafana rebuild | Hub-and-spoke dashboards instead of one crowded page |
| More MCP backends | NetBox, BookStack, and others, read-only |
| Terraform for VM provisioning | Infrastructure as code |

### Paused

| Item | Why |
|------|-----|
| Azure Blob offsite backup | Built and run in 2026. The nightly set outgrew the upload window |
| ZFS migration | Design not settled. Nodes run LVM-thin today |

---

## Repository Structure

```
Alliance-homelab-infrastructure/
├── README.md
├── alliance-fleet-architecture.html   <- Architecture page (GitHub Pages)
├── docs/
│   ├── ARCHITECTURE.md                <- Placement and dependencies
│   ├── SECURITY.md                    <- Security design, and what is left out here
│   └── LESSONS.md                     <- Operational lessons
├── projects/
│   ├── active-directory-lab/          <- Hybrid AD and Entra Connect
│   ├── agent-platform/                <- AI agents and MCP gateway
│   ├── ai-platform/                   <- GPU inference
│   ├── backup-recovery/               <- vzdump, dumps, restore proof
│   ├── bd1-job-tracker/               <- BD-1 assistant (archived)
│   ├── dfir-lab/                      <- Forensics VMs
│   ├── docker-secrets-platform/       <- Komodo and Infisical
│   ├── fleet-codex/                   <- Documentation as code
│   ├── ghost-squadron/                <- K3s resilience cluster
│   ├── identity-access/               <- Authentik SSO
│   ├── job-radar/                     <- Job discovery pipeline
│   ├── network-segmentation/          <- Segments, DMZ, tunnel
│   ├── observability/                 <- Metrics and monitoring
│   └── security-monitoring/           <- Wazuh SIEM
└── blog/                              <- Longer write-ups
```

---

## Related

| Repo | Description |
|------|-------------|
| [technical-writeups](https://github.com/timanlemvo/technical-writeups) | Incident forensics, infrastructure hardening, and systems troubleshooting documentation |

---

**Contact:** [LinkedIn](https://linkedin.com/in/timanlemvo) · [Portfolio](https://tima.dev) · timanlemvo@gmail.com

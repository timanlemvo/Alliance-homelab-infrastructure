# Ghost Squadron: K3s Resilience Layer

A three-node K3s cluster on Raspberry Pi 4B hardware, isolated on its own VLAN, built to remove single points of failure from the Alliance Fleet's Proxmox side.

**Stack:** K3s (3 servers, embedded etcd) | Ubuntu Server 26.04 LTS | Raspberry Pi 4B (2GB) | UniFi VLAN 60 "Endor" | Tailscale

---

## Why It Exists

The fleet's most important shared services sit on a few Proxmox nodes. DNS and the reverse proxy live on Node-C, and the alert pipeline and uptime monitoring live on Node-B. When one of those nodes goes down, the fleet loses DNS or loses the ability to tell me it is down. Ghost Squadron runs secondary copies of those services on separate hardware, a separate network segment, and a different orchestrator.

## Status (December 2026)

| Area | State |
|------|-------|
| K3s cluster (3 servers, embedded etcd) | Running |
| Secondary AdGuard, Uptime Kuma, Grafana, VictoriaMetrics | Running, exposed through MetalLB |
| Beszel and Wazuh agents | On all three nodes |
| Secondary DNS as real failover | In progress. Both resolvers are aligned and the isolated networks can reach them. The full test, stopping the primary, is still to do |
| Dead-man checks for the agent layer | Planned |

## The Nodes

| Node | Role | RAM |
|------|------|-----|
| Phantom | K3s server, first node | 2GB |
| Gauntlet | K3s server | 2GB |
| Nightbrother | K3s server, hosts the secondary AdGuard | 2GB |

All three nodes run the control plane, etcd, and workloads. With three etcd members the cluster tolerates the loss of one node.

## Documentation

1. **[PROBLEM](PROBLEM.md)**: the single points of failure this layer targets.
2. **[IMPLEMENTATION](IMPLEMENTATION.md)**: hardware, network, firewall, K3s install, and the issues hit along the way.
3. **[TRADEOFFS](TRADEOFFS.md)**: why Raspberry Pis, why embedded etcd, and what 2GB of RAM costs.

## Skills Demonstrated

`Kubernetes (K3s)` `etcd HA` `VLAN design` `Firewall policy (default-deny)` `Linux administration (Ubuntu, netplan, chrony)` `Resilience and fault-domain design` `Troubleshooting and documentation`

## Incident writeups

- [K3s Node Rejects Its Own Certificates: Clock Skew on a Raspberry Pi With No RTC](https://github.com/timanlemvo/technical-writeups/tree/main/k3s-node-clock-skew-certificate-rejection)
- [K3s Third Server Fails to Join: etcd "Peer URLs already exists" and an Empty node-ip](https://github.com/timanlemvo/technical-writeups/tree/main/k3s-etcd-join-peer-url-conflict)

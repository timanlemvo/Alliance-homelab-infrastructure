# Implementation: Ghost Squadron

Build log from 16 to 18 October 2026. See the [README](README.md) for the current state. Addresses are placeholders.

## 1. Hardware and OS

- 3x Raspberry Pi 4B, 2GB RAM (1.8Gi usable), 128GB SanDisk High Endurance microSD each
- Ubuntu Server 26.04 LTS, flashed with Raspberry Pi Imager
- Full `apt` upgrade and reboot on all three before touching K3s
- K3s prerequisites checked: memory cgroup enabled and `vxlan` module loads, so no `cmdline.txt` edit was needed
- Swap left off on purpose
- Tailscale on all three for remote access

## 2. Network

**VLAN 60 "Endor"** was created on the UDM as ENDOR_SUBNET with DNS pointing at AdGuard (ADGUARD_IP) and 1.1.1.1 as fallback. During the build, two of the Pis sat behind a small managed switch on a trunk port. They have since moved to direct ports on the main switch.

**Static addressing** is set per node in a netplan file (`60-ghost-squadron.yaml`) with a static address, a default route via ENDOR_GATEWAY_IP, and DNS pointing at AdGuard with 1.1.1.1 as fallback. cloud-init's network configuration is disabled so netplan is not regenerated. Fixed-IP entries for .11, .12, and .13 also exist in UniFi.

## 3. Firewall (UDM LAN In)

The segment is default-deny toward the internal networks, with DNS as the first exception. Each integration added since has its own narrow rule.

Existing rules already cover management access from my workstation and return traffic (established/related). Tested from all three Pis: DNS resolves, the internet works, and the Proxmox web UI on the management network is blocked.

## 4. K3s

| Setting | Value |
|---------|-------|
| Version | v1.36 (at build time) |
| Topology | 3 servers, embedded etcd, no dedicated agents |
| First node | Phantom, installed with `--cluster-init` |
| Disabled components | Traefik, servicelb, metrics-server |
| Explicit `--node-ip` | Set on every install command, different on each node |

Result: `kubectl get nodes` shows three Ready nodes with control-plane and etcd roles. Idle, Phantom used about 856Mi with about 976Mi available, running only CoreDNS and the local-path provisioner. That leaves roughly 900Mi per node for workloads.

## 5. Issues Hit and Fixed

| Issue | Cause | Fix |
|-------|-------|-----|
| SSH to the wrong address failed with password errors | The address belonged to the US-8 switch, not a Pi | Found the real IPs in the UniFi client list |
| DHCP lease but no ping to the gateway | Port native network was set to None | Native network set to Default |
| Pi did not pick up a new lease after a port change | A port change does not force a DHCP renewal | Unplugged the cable for five seconds |
| One Pi unreachable behind the GS108Tv3 | Uplink port's tagged VLAN setting was Block All | Changed to Allow All |
| Internet blocked from Endor | First version of the drop rule left Destination as Any | Set destination to the `Fleet-Internal` list |
| K3s join failed with etcd "Peer URLs already exists" | Reused another node's `--node-ip` | Reinstalled with the node's own address |
| K3s join failed with `invalid node-ip` | The shell variable holding the address was empty | Typed the address in directly |
| kubectl "certificate not yet valid" on one node | Pi booted with a stale July clock (no battery-backed RTC) | Set the date by hand and let chrony step it. Did not touch the K3s certificates |

## 6. After the Build

- MetalLB hands out a small address pool, so AdGuard, Uptime Kuma, and Grafana each get a stable address.
- The secondary AdGuard first hit its memory limit when a large blocklist was added. Raising the limit fixed it, which matters on a 2GB node.
- CoreDNS in the cluster forwards the public domain to a public resolver. Without that, half the external checks got an internal answer.
- Wazuh agents went on one node at a time, with a wait in between, because the nodes also run etcd.

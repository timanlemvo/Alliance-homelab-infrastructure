# Network Segmentation and Edge

Eight network segments, one public hostname, and a DMZ with a single tenant.

**Stack:** UniFi Dream Machine | UniFi switching | Cloudflare Tunnel | Nginx Proxy Manager | AdGuard Home | Tailscale

## Segments

| Segment | Holds | Rule of thumb |
|---------|-------|---------------|
| Management | Hypervisors, DNS, reverse proxy | Reached from admin devices |
| Services | Application workloads | Cannot start connections to Management without a reason |
| IoT | Smart home devices | Controlled locally, no internet by default |
| DMZ | The tunnel connector | One path inward |
| Bot-Net | AI agents | Named allowlist |
| Endor | K3s cluster | Default-deny toward the fleet |
| Guest | Visitors | Internet only |
| DFIR | Forensics VMs | Evidence store, DNS, internet |

Exact rules, ports, and addresses are left out on purpose.

## Status (December 2026)

| Area | State |
|------|-------|
| Eight segments with tested isolation | Running |
| Tunnel connector alone in the DMZ | Done, November 2026 |
| Firewall policy cleanup | 250 entries cut to 148 in the first pass |
| DNSSEC and email spoofing protection on the public domain | Active |
| Host firewalls inside a segment | Planned as its own phase |

## Documentation

1. **[PROBLEM](PROBLEM.md)**: a flat trust model and an assumed exposure.
2. **[TRADEOFFS](TRADEOFFS.md)**: what each boundary costs.
3. **[IMPLEMENTATION](IMPLEMENTATION.md)**: how it was built and tested.

## Related

- [Check the Exposure Before the Defense](https://tima.dev/blog/check-the-exposure-before-the-defense/)
- [The Network Layer](https://tima.dev/blog/alliance-fleet-network-layer/) (the original February 2026 design)

## Azure parallel

Segments map to subnets, UniFi policies to NSG rules with priorities, and the tunnel to Entra application proxy. The two habits that carry over are checking rule order and checking hit counts (AZ-104).

## Incident writeups

- [UniFi Firewall Rule Ordering: Inter-VLAN Access Blocked Despite Permit Rules](https://github.com/timanlemvo/technical-writeups/tree/main/unifi-vlan-firewall-rule-ordering)
- [Cloudflare Tunnel Returning Empty 401s](https://github.com/timanlemvo/technical-writeups/tree/main/cloudflare-tunnel-silent-access-policy-401)
- [Intermittent ERR_CONNECTION_CLOSED: A Force-DNS NAT Rule Catching AdGuard's Own Upstream Queries](https://github.com/timanlemvo/technical-writeups/tree/main/adguard-force-dns-nat-redirect-loop)
- [UniFi Port Profiles: A Native Network of "None" and a Trunk Set to Block All](https://github.com/timanlemvo/technical-writeups/tree/main/unifi-port-profile-native-vlan-and-trunk-settings)

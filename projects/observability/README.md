# Observability

Three tools for three questions, and a second set of eyes on separate hardware.

**Stack:** Telegraf | InfluxDB 2.x | Grafana | Beszel | Uptime Kuma | VictoriaMetrics | UnPoller | Discord

| Question | Tool |
|----------|------|
| Does it respond? | Uptime Kuma |
| How is this host doing right now? | Beszel |
| What happened over time, and should it alert? | Telegraf, InfluxDB, Grafana |
| Is the fleet itself still there? | Uptime Kuma, Grafana, and VictoriaMetrics on [Ghost Squadron](../ghost-squadron/) |

## Status (December 2026)

| Area | State |
|------|-------|
| 10-second metrics from the Proxmox hosts | Running |
| Host view in Beszel | Running |
| UniFi metrics through UnPoller | Running |
| Second monitoring set on the K3s cluster | Running |
| Grafana rebuild into one hub and several focused dashboards | Planned |
| Alert routing cleanup | In progress |

## Documentation

1. **[PROBLEM](PROBLEM.md)**: a crash that left no local evidence.
2. **[TRADEOFFS](TRADEOFFS.md)**: overlap between tools, and where each one lives.
3. **[IMPLEMENTATION](IMPLEMENTATION.md)**: the pipeline, the queries, and the lessons.

## Related

- [Building a TIG Stack for Homelab Observability](https://tima.dev/blog/tig-stack-homelab-observability/)
- [Beszel: Host-Level Monitoring Without Running Another Stack](https://tima.dev/blog/beszel-host-monitoring-hub-and-agents/)
- [Proxmox VFIO Lockup Forensics](https://github.com/timanlemvo/technical-writeups/tree/main/proxmox-vfio-lockup-forensics)

## Azure parallel

Telegraf to InfluxDB maps to the Azure Monitor agent and a Log Analytics workspace, Flux to KQL, and Grafana contact points to action groups (AZ-104).

## Incident writeups

- [The Alert Worked and Nobody Read It: AdGuard's Query Log Filled the DNS Server](https://github.com/timanlemvo/technical-writeups/tree/main/adguard-query-log-fills-root-disk)

# Tradeoffs: Observability

## Three tools instead of one

**Gain:** Each answers its own question well. A service can pass every reachability check while its host runs out of memory.
**Cost:** Three places to look, and overlap that has to be kept on purpose.

## 10-second resolution with 30-day retention

**Gain:** Precise timelines for an investigation.
**Cost:** Storage, and nothing older than a month. A separate long-retention bucket for host metrics would be the improvement.

## Host agents as plain binaries

Beszel's agent runs directly on the hosts, because an agent in a container sees only part of the hardware. The cost is another service to install and update on every host.

## Where the monitors live

The Beszel hub runs on the GPU VM, so a kernel update there takes it down too. Uptime Kuma runs on another node, and a second one runs on the K3s cluster. Monitors should not share a failure with what they watch.

## Alerts that post directly

Grafana and Uptime Kuma post to Discord themselves instead of going through n8n. That means more places to configure, and it means they keep working when n8n is down.

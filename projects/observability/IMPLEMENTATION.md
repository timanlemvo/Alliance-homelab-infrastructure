# Implementation: Observability

## 1. Metrics pipeline

```
Telegraf (each host) --> InfluxDB (Node-B) --> Grafana (Node-B) --> Discord
```

Telegraf collects CPU, memory, disk, network, and system metrics every 10 seconds. The GPU VM adds temperature, utilization, memory, and power through the `nvidia_smi` input.

```toml
[agent]
  interval = "10s"
  flush_interval = "10s"

[[outputs.influxdb_v2]]
  urls = ["http://INFLUXDB_IP:8086"]
  token = "${INFLUX_TOKEN}"
  organization = "ORG"
  bucket = "telegraf"
```

## 2. The query that solved the crash

The last data point a host sent before it stopped:

```flux
from(bucket: "telegraf")
  |> range(start: 2026-02-09T15:00:00Z, stop: 2026-02-09T16:00:00Z)
  |> filter(fn: (r) => r._measurement == "cpu" and r.cpu == "cpu-total")
  |> filter(fn: (r) => r.host == "NODE_A")
  |> last()
```

That timestamp anchored the investigation, and the metrics before it ruled out load and memory.

## 3. Host view

Beszel's hub runs as a container behind the reverse proxy, with single sign-on. The proxy needs WebSocket support, or the live view stops updating.

On the first hosts, the installer wrote the service file without the hub address and token. The agent was running and reporting to nobody. Checking the hub, not the service status, is what shows that.

## 4. Second set on K3s

Ghost Squadron runs its own Uptime Kuma, Grafana, and VictoriaMetrics. It also checks the public analytics endpoint through the tunnel, which the internal monitor cannot do, because internal DNS answers with the local proxy.

## 5. Lessons

- **Installed is not the same as collecting.** Check the destination.
- **Know what a monitor really tests.** An internal check can stay green while the public path is down.
- **A cached file is a poor health check.** Use an endpoint that is generated each time.
- **An alert in a channel nobody reads is not an alert.** A full DNS disk was reported for more than two days before anyone saw it.

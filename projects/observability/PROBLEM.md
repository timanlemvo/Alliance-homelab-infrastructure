# Problem: No Evidence After a Crash

## What was missing

Without monitoring, a failure is noticed when somebody tries to use the service. By then the cause may be hours old.

The gap became concrete in February 2026, when Node-A locked up completely. Its logs were held in memory and never reached the disk, so nothing useful was left on the machine. The only evidence was the metrics it had been sending to another node every 10 seconds, up to the moment it stopped.

## Requirements

- Metrics leave the host they describe
- Fine enough resolution to place an event in time
- Reachability checks that are separate from resource metrics
- Something outside the Proxmox cluster that can notice when the cluster is down

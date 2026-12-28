# Tradeoffs: Network Segmentation and Edge

## Only the connector in the DMZ

**Gain:** If the connector is compromised, it can reach one thing: the reverse proxy. It holds no Docker management socket.
**Cost:** It cannot be managed like the other containers, so it is deployed by script.
**Rejected:** a second reverse proxy in the DMZ. It would have doubled certificate and proxy management for one public hostname.

## IoT without internet

**Gain:** Devices cannot report home or be reached through a vendor's cloud.
**Cost:** Some devices need an exception, and each one is written down. A few integrations had to be rebuilt to work locally.

## Narrow rules instead of broad ones

**Gain:** Each allow names a source, a destination, and a purpose.
**Cost:** Every new integration needs its own rule. Monitoring by address also stops testing the proxy and the certificate.

## The gateway cannot see inside a segment

Two hosts on the same segment talk without passing the gateway. Limiting that needs a firewall on the hypervisor, which is a separate phase, because a mistake there can lock out every node.

## Deferred: an intrusion blocker at the proxy

With one public hostname, the value is low. It comes back if more hostnames are published.

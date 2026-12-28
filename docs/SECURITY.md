# Security Design

This describes the design, not the exact configuration.

## Principles

1. **Publish as little as possible.** One hostname is public. It arrives through an outbound-only Cloudflare Tunnel, so the gateway has no inbound port open for it.
2. **Give the edge one job.** The DMZ holds the tunnel connector and nothing else. It has one path inward, to the reverse proxy, and no Docker management socket.
3. **Identity first, with a tested way back in.** Authentik fronts 11 applications. The services that fix the login keep a local fallback, and each fallback has a date next to it.
4. **One identity per workload.** Every Komodo stack gets its own Infisical project and machine identity. No shared tokens.
5. **Read-only until proven otherwise.** Agents read through a gateway with a read-only account at each source. Write actions wait for an approval step a model cannot complete by itself, a separate credential, an audit trail, and a tested rollback.
6. **Treat alert text as untrusted input.** Logs and alerts can carry prompt injection, so agents take instructions only from the operator.

## Azure mapping

| Here | Azure equivalent | Exam |
|------|------------------|------|
| VLANs and UniFi policy | VNets, subnets, NSGs | AZ-104 |
| Cloudflare Tunnel to a reverse proxy | Entra application proxy | SC-300 |
| Authentik OIDC and SAML apps | Entra enterprise applications | SC-300 |
| Break-glass logins, tested and dated | Emergency access accounts | SC-300 |
| Infisical machine identities | Managed identities and Key Vault | AZ-104, SC-300 |
| Entra Connect with Password Hash Sync | The same product, on-premises side | SC-300 |
| Wazuh | Microsoft Sentinel | SC-200 |

## What is left out of this repo

Internal addresses, internal hostnames, port-level firewall rules, account names, tenant and storage account names, tokens, and the list of open hardening items. Examples use placeholders such as `NPM_IP`, `SERVICES_SUBNET`, and `example.com`.

# Docker Control Plane and Secrets: Komodo and Infisical

One place to deploy containers across the fleet, and one place their secrets come from.

**Stack:** Komodo | Portainer | Infisical | Diun | Semaphore | Fleet DM | UnPoller

## How it fits together

- **Komodo Core** runs in its own container on Node-B. An agent on each Docker host connects out to it.
- **Infisical** holds the secrets, with one project and one machine identity per stack.
- **A pre-deploy script** on the host logs in, exports that project's values, and lets the stack read them.
- **Portainer** keeps the older stacks. A stack has one owner for its whole life.

## Status (December 2026)

| Area | State |
|------|-------|
| Komodo with 11 host agents | Running |
| Single sign-on for Komodo and Semaphore (OIDC) and Fleet DM (SAML) | Done |
| Diun update notices | Running, notify only |
| Semaphore automation | Installed. No keys or inventories added yet |
| Fleet DM | Running with one enrolled Windows host |

## Documentation

1. **[PROBLEM](PROBLEM.md)**: scattered workloads and plaintext credentials.
2. **[TRADEOFFS](TRADEOFFS.md)**: two tools side by side, and features left unpaid.
3. **[IMPLEMENTATION](IMPLEMENTATION.md)**: build order, the secrets pattern, and the gotchas.

## Related

- [Komodo First: A Three-Day Build Sprint](https://tima.dev/blog/komodo-first-three-day-build-sprint/)
- [One Secrets Manager, Three Injection Patterns](https://tima.dev/blog/infisical-three-injection-patterns/)
- [Why I Didn't Buy Infisical Pro](https://tima.dev/blog/infisical-pro-declined-per-identity-cost/)

## Azure parallel

One machine identity per stack, reading only its own project, maps to a managed identity with access to one Key Vault. Fleet DM plays the part Intune plays for device inventory (AZ-104, SC-300).

## Incident writeups

- [A Zero-Byte Script Exits 0: Why Rotated Secrets Never Reached the Service](https://github.com/timanlemvo/technical-writeups/tree/main/empty-script-exits-zero-stale-secrets)
- [Two Containers I Broke While Patching Them: docker run vs Compose](https://github.com/timanlemvo/technical-writeups/tree/main/docker-run-lost-network-and-share-config)
- [One Error Message, Three Faults: Browser Uploads to a Self-Hosted S3 Bucket](https://github.com/timanlemvo/technical-writeups/tree/main/garage-s3-upload-three-stacked-faults)

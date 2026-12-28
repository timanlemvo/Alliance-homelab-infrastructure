# Lessons

Each of these cost time at least once. Longer versions are in [technical-writeups](https://github.com/timanlemvo/technical-writeups) and on the [blog](https://tima.dev/blog).

## Failures that reported success

- **An empty script exits 0.** A secrets script was truncated to zero bytes. Rotated secrets never reached the service, and every run looked clean. It now fails closed.
- **A dropped mount is still a directory.** When an NFS mount failed, backups kept writing to the root disk underneath it. The storage definition now checks that the path is a mount point.
- **An agent will report work it did not do.** Tool calls that never ran were described as finished. Results are now checked by a script, not by the agent.

## Documentation drift

- **Count from the live system.** The docs said single sign-on covered more than 15 services. The provider list said seven.
- **"Remediated" expires.** A restart policy fixed in February had regressed by August. Fixes that matter need a recheck date.

## Shared dependencies

- **A rule that applies to everything applies to its own enforcer.** A force-DNS rule caught the resolver's own upstream queries.
- **Unbounded callers find the one shared resource.** One request per alert was enough to push the GPU to 91C. Fixing the sender mattered more than the power cap.

## Access

- **Date the break-glass test.** One fallback admin account had not been used in ten months.
- **Re-prove it after an upgrade.** A proof from before the upgrade says nothing about after it.

## Hardware

- **Check the clock before the certificate.** A Raspberry Pi has no battery-backed clock, and a stale date looks like a certificate fault.

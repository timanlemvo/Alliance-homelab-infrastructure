# Backup and Recovery

Nightly backups for the fleet, a restore that was actually tested, and an honest status for the offsite copy.

**Stack:** Proxmox vzdump | PostgreSQL dumps | NFS | Azure Blob Storage | azcopy | n8n checks

## Layers

| Layer | What it covers | State |
|-------|----------------|-------|
| Snapshot before a change | A bad update | In use |
| Nightly vzdump, one job per node | Losing a guest or a node | Running |
| Nightly database dump for Authentik | Corruption that a VM backup would copy | Running |
| Offsite copy to Azure Blob Storage | Losing the site | Built and run, paused since October 2026 |
| Proxmox Backup Server | Deduplicated, incremental backups | Planned |

The GPU VM is excluded on purpose, because it can be rebuilt and its backups were the largest in the set.

## Proof

- A container was restored under a spare ID with its network removed, booted, and answered on its own health endpoint. It was then destroyed.
- A VM restore and a database restore have not been tested yet.

## Documentation

1. **[PROBLEM](PROBLEM.md)**: backups that looked complete and were not.
2. **[TRADEOFFS](TRADEOFFS.md)**: retention, offsite cost, and what is excluded.
3. **[IMPLEMENTATION](IMPLEMENTATION.md)**: the jobs, the checks, and the restore test.

## Related

- [Four Months of Backups, Wrong Volume](https://tima.dev/blog/node-a-disk-pressure-nfs-mount/)
- [Auditing a Backup Strategy I Thought I Already Had](https://tima.dev/blog/backup-recovery-posture-audit/)

## Azure parallel

Blob access tiers, lifecycle rules, and SAS scoping are AZ-104 storage objectives. The coverage audit is the same exercise as checking which VMs are missing from a Recovery Services vault policy.

## Incident writeups

- [I Ran fsck on the Only Copy: Recovering a VM From a Failing NVMe Pool](https://github.com/timanlemvo/technical-writeups/tree/main/nvme-write-fault-image-before-repair)
- [38 Workflows Gone: The n8n Volume That Was Always Empty](https://github.com/timanlemvo/technical-writeups/tree/main/n8n-volume-mounted-to-wrong-path)
- [Proxmox Backups Silently Filled the Root Disk When an NFS Mount Dropped](https://github.com/timanlemvo/technical-writeups/tree/main/proxmox-vzdump-fills-root-when-nfs-mount-drops)

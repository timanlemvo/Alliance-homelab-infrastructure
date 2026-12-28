# DFIR Lab

Two forensics VMs on an isolated network segment, working from read-only evidence.

**Stack:** Tsurugi Linux | ArchStrike | Autopsy | The Sleuth Kit | ddrescue | NFS | Proxmox

| VM | System | Use |
|----|--------|-----|
| Raddus | Tsurugi Linux | Ready-made toolset, including Apple artifact tools |
| Scimitar | Arch with ArchStrike repositories | Building tools by hand on a rolling base |

Both stay powered off unless a case needs them.

## Status (December 2026)

| Area | State |
|------|-------|
| Two analysis VMs | Built. Two others were removed |
| Dedicated isolated segment | Done, October 2026 |
| Read-only evidence store | Done, November 2026 |
| Nightly backup of both VMs | Running |
| Second copy of the evidence store | Open |

## Documentation

1. **[PROBLEM](PROBLEM.md)**: handling old drives without damaging them.
2. **[TRADEOFFS](TRADEOFFS.md)**: two VMs kept out of four, and strict isolation.
3. **[IMPLEMENTATION](IMPLEMENTATION.md)**: the segment, the evidence store, and the rules.

## Related

- [Four DFIR Setups, Two Keepers](https://tima.dev/blog/dfir-lab-two-vms-old-drives/)
- [The Disk That Only Failed Halfway](https://tima.dev/blog/nvme-write-fault-ddrescue-recovery/)
- [Network Segmentation](../network-segmentation/)

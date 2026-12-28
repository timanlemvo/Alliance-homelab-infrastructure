# Implementation: DFIR Lab

## 1. Network

Both VMs sit on a segment of their own. They can reach DNS, the evidence store, a remote desktop relay, and the internet. They cannot reach the other internal networks, and nothing except management can start a connection to them.

The isolation was tested from both VMs, with allowed and blocked targets.

## 2. Evidence store

An external drive on Node-A, exported over NFS to the two VMs only.

| Folder | VM access |
|--------|-----------|
| `evidence`, `cases`, `tools` | Read only |
| `working`, `output` | Read and write |

Root on a VM is mapped to an unprivileged user on the store, so even a root shell cannot alter the evidence.

The store was first exported to a whole network with root access. Narrowing it was part of the move.

## 3. Operating rules

1. Image first, then work on the image.
2. One VM at a time, powered off afterwards.
3. Read a damaged or dirty volume with The Sleuth Kit instead of mounting it.
4. Put results in `output`, never next to the evidence.

## 4. Issues hit and fixed

| Issue | Cause | Fix |
|-------|-------|-----|
| Old Mac volume would not mount | Dirty journal | Read it directly with The Sleuth Kit |
| iOS parser ran and produced nothing | A flag listed paths instead of running plugins | Dropped the flag |
| Installer image failed | Its packages were older than the repositories | Current Arch plus added repositories |
| Backup mounts failed at boot | They were nested under a removable drive | Gave each drive its own mount path |

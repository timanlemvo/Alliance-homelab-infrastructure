# Tradeoffs: Backup and Recovery

## All guests, or a chosen list

Three nodes back up every guest, so new ones are covered automatically. Node-A uses a list, because its GPU VM is excluded.

**Cost:** Anything new on Node-A has to be added by hand. That step is part of building a guest there.

## Short local retention

**Gain:** The local drive holds a rolling set without filling up.
**Cost:** Little history. A fault noticed late may be older than the oldest backup.

## Azure Blob Storage with azcopy

**Why:** Low cost for data that is written once and rarely read, native resumable uploads, and direct practice with Azure storage.
**Rejected:** the managed Azure Backup service, which added cost for something that only needs to hold files.
**What went wrong:** the nightly set outgrew the upload window. The job is paused, not abandoned. Until it resumes there is no current offsite copy, and this page says so on purpose.

## Deletions are not copied offsite

If something deletes the local backups, the offsite copy should survive it. The cost is storage growth, handled with lifecycle rules.

## Waiting on Proxmox Backup Server

It would solve the size problem with deduplication. It needs more memory than the target node has today, and building it twice makes no sense.

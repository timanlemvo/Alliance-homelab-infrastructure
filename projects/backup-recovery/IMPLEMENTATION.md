# Implementation: Backup and Recovery

## 1. Nightly jobs

Each node runs its own vzdump job at midnight, in snapshot mode with zstd compression, to a shared drive attached to Node-B.

The storage definition checks that the path is a real mount point:

```bash
pvesm set <storage> --is_mountpoint yes
```

Without that line, a dropped share looks like an empty directory and the job writes to the root disk.

Two more safeguards sit on the nodes:

- Empty mount directories are marked immutable, so nothing can be written there while the mount is missing.
- Drives are mounted by UUID, because USB device letters change between boots.

## 2. Database dumps

A scheduled script dumps PostgreSQL separately. The first version could report success after a failed dump. The rewrite:

- fails if any part of the pipeline fails
- writes to a temporary file and moves it into place only when it is not empty
- records its status after the dump, not after the cleanup
- creates files that only root can read

An n8n workflow checks the age and size of the newest dump every day.

## 3. Access to the backup drive

The share was once exported to two whole networks with root access. It is now exported to the four nodes only, and the database host sees only its own folder.

## 4. The restore test

1. Restored the newest backup of a container under a spare ID
2. Removed its network card and start-on-boot setting before the first start, so it could not collide with the original
3. Started it and checked the service from inside
4. Destroyed the copy and confirmed the original was untouched

## 5. Checking the night's work

Count the finished lines per node in the vzdump logs and compare with the expected number. A missing line is easier to spot than a missing alert.

## 6. Still to do

- Restore a VM and a database dump
- Alert when the storage goes inactive
- Resume an offsite copy

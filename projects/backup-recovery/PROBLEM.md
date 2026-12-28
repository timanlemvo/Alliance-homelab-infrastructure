# Problem: Backups That Looked Complete

## A guest that was never backed up

A storage fault took down the VM that holds the wiki, the Git server, and the network records. It was recovered. During the recovery it turned out that the VM had never been in a backup job, because it was created after the job was defined.

## Backups in the wrong place

The backup share dropped out silently on two different nodes. The path still existed as an ordinary directory, so the jobs kept writing to the node's own root disk and kept reporting success. On the first node that went on for about four months.

## No proof of recovery

There were backups, and nobody had restored one.

## Requirements

- Every guest is either covered or excluded on purpose
- A missing backup target makes the job fail loudly
- Databases get their own dump
- At least one restore proven end to end

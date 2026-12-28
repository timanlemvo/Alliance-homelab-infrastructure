# Problem: Too Much Trust, Too Many Rules

## Trust was too wide

A consumer smart plug, a forensics VM, and a hypervisor should not share a network. As the fleet grew, new kinds of workload arrived that needed their own boundary: AI agents that read untrusted text, forensics VMs that handle unknown files, and a K3s cluster that has to stay up when the rest does not.

## The edge did more than one job

The tunnel connector ran on the same VM as the automation engine and the password manager. It was the only thing on the internet-facing path, and it had the most sensitive neighbors.

## The rules had drifted

The policy table had grown to 250 entries. Some covered zones with no networks in them, some could never match, and some were shadowed by an earlier copy. A rule that exists is not a rule that works.

## Exposure was assumed, not measured

A plan to add an intrusion blocker assumed that every proxied service was reachable from the internet. Nobody had checked.

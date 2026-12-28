# Problem: Scattered Containers, Plaintext Secrets

## Where things stood

Docker workloads lived on many hosts and were managed from one tool that was not meant to grow further. New services were waiting for a home: network metrics, image update notices, an automation runner, and endpoint management.

Secrets were worse. They sat in `.env` files, compose files, and scripts across the fleet. Nobody could say which service held which credential, and rotating one meant finding every copy.

## What was missing

- **A single deployment point** that worked across hosts
- **A source of truth for secrets,** with an identity per consumer
- **Notice of image updates** without automatic updates
- **A rule for ownership,** so no stack is managed from two places

## Constraints

- Self-hosted, operated by one person
- Existing stacks work and should not be moved just for tidiness
- Patching stays a manual decision

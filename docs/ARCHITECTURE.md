# Architecture

State as of December 2026. Addresses and firewall rules are left out on purpose.

## Placement

| Node | Role | Why it lives there |
|------|------|--------------------|
| Node-A, Millennium Falcon | AI, agents, forensics | It has the GPU. Services unrelated to AI stay off it |
| Node-B, CR90 Corvette | Identity, secrets, data, Docker control plane | Most cores and memory after Node-A, and the local backup target is attached here |
| Node-C, Gozanti Cruiser | DNS, reverse proxy, tunnel, SIEM | Two bonded NICs and a steady, light load |
| Node-D, GR-75 Transport | Domain controller, documentation, Home Assistant | Added in October 2026 so the other nodes can be patched one at a time |
| Ghost Squadron (3x Raspberry Pi 4B) | Secondary DNS and monitoring | Separate hardware, network, and orchestrator |

Four Proxmox votes need three for quorum, so the cluster survives the loss of one node. That is the same tolerance as three nodes. The gain from the fourth is maintenance room, not fault tolerance.

## Dependencies

| If this stops | What is affected | What still works |
|---------------|------------------|------------------|
| Node-C | Primary DNS, the reverse proxy, the public analytics endpoint, the SIEM | Ghost Squadron monitoring, direct access to the nodes |
| Node-B | Single sign-on, secrets, dashboards, n8n alert routing | Local fallback logins, Ghost Squadron monitoring |
| Node-A | Local models and the agents that use them | Everything else. Nothing critical depends on a model |
| Node-D | The domain, documentation, home automation | Everything else |
| One Pi | Capacity | The K3s control plane keeps quorum with two of three |

## Docker

Two control planes run side by side, with one owner per stack. Komodo owns every new stack. Portainer keeps the older ones until there is a reason to move them. A stack is never managed by both.

Each Komodo stack has its own Infisical project and its own machine identity with read access. A pre-deploy step exports the environment on the host at deploy time, so secrets stay out of compose files and out of this repo.

## Agents

| Agent | Runs on | Job |
|-------|---------|-----|
| L3-37 (Hermes) | Its own VM | Coordinates and advises |
| AP-5 (ZeroClaw) | Fulcrum | Answers alert questions |
| K-2SO (discord.js) | Fulcrum | Read-only status commands |

L3-37 and AP-5 use local models on the GPU node. They read fleet data through holonet, a self-hosted MCP gateway. Its first backend is Wazuh.

## Storage and backup

Nodes run LVM-thin on NVMe. Every node runs a nightly vzdump job to a shared local target. Tantive-III, the GPU VM, is excluded on purpose because it can be rebuilt. A container restore has been proven end to end. The offsite copy to Azure Blob Storage was built and run, and is paused until the upload window problem is solved.

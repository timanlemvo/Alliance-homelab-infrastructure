# AI Platform: Tantive-III GPU Inference Stack

Local LLM inference and image generation running on the Alliance Fleet's only GPU node.

## Overview

Tantive-III is a dedicated VM on Node-A (Millennium Falcon) with an NVIDIA RTX 4000 SFF Ada (20GB VRAM) passed through via VFIO. The platform runs a full Docker Compose stack: **Ollama** for LLM inference, **OpenWebUI** for browser-based chat, **AnythingLLM** for RAG workflows, and **ComfyUI** for image generation.

| Component | Purpose |
|-----------|---------|
| Ollama | LLM inference engine |
| OpenWebUI | Chat interface, internal only |
| AnythingLLM | RAG document workflows |
| ComfyUI | Image generation (manual launch only) |

## Key Constraints

- **12GB VM RAM ceiling**: PCIe init stalls above this threshold
- **20GB VRAM budget**: Ollama (~12GB) and ComfyUI (~8GB) are mutually exclusive
- **ComfyUI runs with `restart: "no"`**: crash-loop prevention after VFIO lockup incident v2
- **GRUB hardening**: `pcie_aspm=off pci=noaer nmi_watchdog=1` on Node-A

## Documentation

Read in order:

1. **[PROBLEM](PROBLEM.md)**  Why the platform exists: idle GPU, API costs, privacy concerns, and the inference gap in the fleet.
2. **[TRADEOFFS](TRADEOFFS.md)**  What was gained and sacrificed: cloud vs. local calculus, VFIO lockup incidents, VRAM budgeting, operational overhead, and when to reconsider.
3. **[IMPLEMENTATION](IMPLEMENTATION.md)**  How it was built: VFIO setup, VM deployment, docker-compose.yml, model installation, ComfyUI stability rules, and testing.

## Models

Models are routed by task, and the roster changes often. As of December 2026:

| Model | Use |
|-------|-----|
| qwen3:14b (64K context variant) | L3-37, the coordinating agent |
| qwen3.5:9b (32K context variant) | AP-5, the alert agent |
| qwen2.5-coder:14b | Scripts and configuration |
| deepseek-r1:14b | Longer troubleshooting |
| bge-m3 | Embeddings |

## Thermal protection

An alert workflow once sent one request per event, and the GPU reached 91C with nobody using it. Three independent layers now protect it:

1. A watchdog that stops inference above a temperature limit
2. A circuit breaker that allows one request at a time
3. A hardware power cap that survives a reboot

Each was tested by making it fire. The sender was fixed first, which is the part that solved the problem.

## Related Projects

- **[Security Monitoring](../security-monitoring/)**: Wazuh SIEM with Wazuh-to-Discord alert pipeline
- **[Identity & Access](../identity-access/)**: Authentik SSO zero-trust identity platform

## Incident writeups

- [Diagnosing a Silent Hard Lockup on a Proxmox VFIO Node Using Only External Telemetry](https://github.com/timanlemvo/technical-writeups/tree/main/proxmox-vfio-lockup-forensics)
- [GPU Thermal Runaway From an Agent Request Flood](https://github.com/timanlemvo/technical-writeups/tree/main/ollama-gpu-thermal-runaway-agent-request-flood)
- [Documented as Fixed, Still Broken: A Restart Policy That Came Back](https://github.com/timanlemvo/technical-writeups/tree/main/comfyui-restart-policy-fix-reverted)
- [NVIDIA Driver Missing After a Kernel Update: DKMS Without Matching Headers](https://github.com/timanlemvo/technical-writeups/tree/main/nvidia-dkms-module-missing-after-kernel-update)

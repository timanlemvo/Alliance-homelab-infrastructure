# AI Agents and MCP Gateway

Three agents with narrow jobs, and one gateway that lets them read live fleet data without holding credentials for it.

**Stack:** Hermes Agent | ZeroClaw | discord.js | MCPJungle | Wazuh MCP server | Ollama | Komodo | Infisical

## The pieces

| Piece | Runs on | Job |
|-------|---------|-----|
| L3-37 (Hermes) | Its own VM on Node-A | Coordinates and advises |
| AP-5 (ZeroClaw) | Fulcrum, Node-C | Answers alert questions |
| K-2SO (discord.js) | Fulcrum, Node-C | Read-only status commands |
| holonet (MCPJungle) | Its own VM on Node-A | Authenticated gateway to fleet data |

L3-37 and AP-5 run on local models. All three agents live on an isolated network segment.

## Status (December 2026)

| Area | State |
|------|-------|
| L3-37 and AP-5 answering on Discord | Running |
| holonet with Wazuh as the first backend | Running |
| Both agents reading live Wazuh data through it | Proven. Both gave the same agent count |
| More read-only backends | Planned |
| Write actions | Not built, on purpose |
| Retiring Jocasta, the previous agent | In progress |

## Documentation

1. **[PROBLEM](PROBLEM.md)**: what the previous agent got wrong.
2. **[TRADEOFFS](TRADEOFFS.md)**: one gateway, local models, and no write access.
3. **[IMPLEMENTATION](IMPLEMENTATION.md)**: the build, the access model, and what broke.

## Related

- [Rebuilding the Agent From Scratch Instead of Patching It](https://tima.dev/blog/hermes-rebuilt-from-scratch-l3-37/)
- [AI Platform](../ai-platform/): the GPU inference host
- [Security Monitoring](../security-monitoring/): the first data source

## Azure parallel

A read-only account per source behind one gateway is the same idea as a managed identity with a Reader role. The agent never holds the source credential, and the role decides what is possible (AZ-104, SC-300).

## Incident writeups

- [An LLM Agent That Reported Success for Actions It Never Took](https://github.com/timanlemvo/technical-writeups/tree/main/llm-agent-fabricated-success-reports)

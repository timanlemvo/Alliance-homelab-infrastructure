# Tradeoffs: AI Agents and MCP Gateway

## Rebuild instead of repair

**Gain:** A known baseline. Copied configuration is where old behavior survives.
**Cost:** All previous setup was lost, and the old agent has to run alongside until its remaining jobs are moved or dropped.

## One gateway instead of a credential per agent

**Gain:** Agents hold one gateway token. Source credentials stay on the gateway.
**Cost:** The gateway holds a credential for everything it connects to, so it has to be protected before anything is added to it.

## Access is per server, not per tool

MCPJungle can group tools, which shortens the list an agent sees. The group does not restrict what the client's token can reach on that server.

**Consequence:** The tool group is a convenience, not a control. The write protection is the read-only account at the source.

## Local models

**Gain:** No fleet data leaves the network, and there is no per-token cost.
**Cost:** Speed and accuracy. The first answer through the gateway took about 8 minutes. Turning off model reasoning made plain chat faster and tool calls worse. Small models also add claims that no tool checked, so numbers are read from the tool output, not the prose.

## Two frameworks

**Gain:** AP-5 stays small and locked down, with a fixed command list. L3-37 gets the fuller framework.
**Cost:** Two configuration formats and two sets of quirks.

## No write actions yet

Restarts, updates, and active response wait for four things: an approval step a model cannot complete by itself, a separate write credential, an audit trail, and a tested rollback.

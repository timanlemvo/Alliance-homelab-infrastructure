# Implementation: AI Agents and MCP Gateway

Built 24 to 27 December 2026. Addresses are left out.

## 1. L3-37

A new Debian 13 VM on Node-A with Docker, deployed as a Komodo stack.

- Image pinned by digest, so a redeploy cannot pull something different
- Memory and CPU limits on the container
- Environment exported from its own Infisical project before each deploy
- Model served by Ollama on the GPU host, with a 64K context built into the model variant, because the API endpoint ignores a context size sent with the request

Its instructions say it coordinates and advises, takes direction only from the operator, is read-only by default, and never prints secrets.

## 2. AP-5

ZeroClaw on Fulcrum, running as an unprivileged user under a systemd user service. It uses a supervised profile: workspace access only, a fixed command list, and an hourly action cap. It survives a reboot, which took one fix, because the service had been started but not enabled.

## 3. holonet

```
L3-37 / AP-5
   |  HTTPS, client token
   v
Nginx Proxy Manager (TLS)
   |
   v
MCPJungle (holonet)
   |  internal Docker network
   v
Wazuh MCP server
   |  read-only API user, read-only indexer user
   v
Wazuh
```

- MCPJungle runs in enterprise mode, so a request without a token gets a 401.
- The Wazuh MCP server publishes no port. Only the gateway can reach it.
- Each agent has its own client token and its own tool group.
- The gateway was initialised on loopback first and exposed afterwards. An uninitialised gateway on the network can be claimed by whoever reaches it first.

## 4. Proof

Both agents were asked how many Wazuh agents were active, and both answered 22. A later question about disconnected agents returned zero from each.

## 5. Issues hit and fixed

| Issue | Cause | Fix |
|-------|-------|-----|
| New secrets ignored after a restart | The environment file is read when the container is created | Destroy and deploy again |
| AP-5 denied having the tools after they loaded | Its saved sessions contained its own earlier denials | Cleared the sessions |
| 401 from the gateway | The wrong token had been pasted from the password manager | Renamed the entries by purpose |
| An empty result reported as an error | The model did not know what to do with an empty list | Added a rule: an empty list means zero |
| Approval replies ignored | Mention-only mode also filtered approvals | Gave each agent its own channel |

## 6. Lessons

- Do not trust a small model's description of its own tools. Test with a direct call.
- When tools appear in the log but not in the answers, look at the saved conversation.
- Alert text is untrusted input. An agent that reads alerts should take instructions from nowhere else.

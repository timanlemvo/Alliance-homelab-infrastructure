# Fleet Codex: Documentation as Code

Write in a wiki, version in Git, and let a machine notice when it goes stale.

**Stack:** BookStack | Gitea | n8n | NetBox | Authentik OIDC

```
BookStack (writing)  -->  n8n (nightly export)  -->  Gitea (history)
                                                        |
                                              n8n watchdog checks
                                              the age of the last commit
```

## Status (December 2026)

| Area | State |
|------|-------|
| BookStack: 18 shelves, including 10 decision records | Running |
| Nightly export to Gitea as one commit | Built, with a watchdog on commit age |
| Single sign-on across all three tools | Running |
| Agent as a reader of the docs | Changing. Jocasta read a synced copy. The plan is a read-only BookStack backend on the [MCP gateway](../agent-platform/) |
| NetBox records | Out of date. A refresh is planned as its own phase |

## Documentation

1. **[PROBLEM](PROBLEM.md)**: documentation that is confidently wrong.
2. **[TRADEOFFS](TRADEOFFS.md)**: a wiki with Git behind it, and nightly instead of live.
3. **[IMPLEMENTATION](IMPLEMENTATION.md)**: the export, the race condition, and the watchdog.

## Related

- [The Fleet Codex Pipeline](https://tima.dev/blog/alliance-fleet-codex-pipeline/)
- [Thirty-Two Pushes Racing Each Other](https://tima.dev/blog/gitea-atomic-batch-commit-api/)
- [Writing ADRs for a Homelab](https://tima.dev/blog/writing-adrs-for-a-homelab/)

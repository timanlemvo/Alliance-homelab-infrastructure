# Implementation: Komodo and Infisical

First built over three days in November 2026.

## 1. Build order

```
1  Komodo Core        control plane first
2  Host agents        one per Docker host
3  Secrets pattern    Infisical per stack
4  UnPoller           first stack, proves the pattern
5  Diun               same pattern, every host
6  Semaphore          automation runner
7  Fleet DM           endpoint management
8  Verification       backups, exposure, cleanup
```

Each step was checked before the next one depended on it.

## 2. Control plane

Core runs in an LXC built with the community helper script and is reachable from inside the network only. The first login page offered open registration, so that was switched off before anything else.

Agents register with a one-time key, which is deleted after use. The agent version is pinned to match Core, because a newer agent reported a mismatch and its key could not be read by the older version.

## 3. The secrets pattern

1. Create an Infisical project for the stack
2. Create a machine identity with read access to that project only
3. Put the identity's credentials in a root-only file on the host
4. Set the export script as the stack's pre-deploy step

Services that are not compose stacks use what their runtime offers: a wrapper around the start command for a Node.js process, or a systemd pre-start hook for a service that reads an `.env` file.

## 4. Single sign-on

Komodo and Semaphore use OIDC through Authentik. Fleet DM uses SAML. Each keeps a local fallback login that was tested in a clean browser session.

## 5. Issues hit and fixed

| Issue | Cause | Fix |
|-------|-------|-----|
| Deploy succeeds, service fails later | A blank secret exports as an empty string | Check value lengths before deploying |
| Host scripts not found | The built-in agent runs inside a container | Install a host-level agent |
| First SSO login refused | Registration was disabled | Allow it for one login, then disable again |
| Second account created on SSO login | The app does not link to a local user by email | Expected. Keep the local one as fallback |
| Host shown as offline after a reboot | The agent was not enabled at boot | Enable the unit |
| Old credentials found after migration | A pre-update snapshot held a full copy | Search for backups of what you migrated away from |

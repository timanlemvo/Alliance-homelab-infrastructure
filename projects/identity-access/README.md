# Identity & Access: Authentik SSO

Single sign-on for 11 applications in the Alliance Fleet, counted from the provider list and not from memory.

## Overview

Authentik runs on Home One, on Node-B, as a Docker Compose stack with its PostgreSQL database next to it. The original build also used Redis, which later Authentik releases dropped.

## Integrated applications

| Protocol | Applications |
|----------|--------------|
| OIDC | Beszel, BookStack, Gitea, Grafana, Komodo, NetBox, Outline, Portainer, Proxmox, Semaphore |
| SAML | Fleet DM |

AzuraCast stays on local logins because it has no native SSO, and a proxy in front of it would break the public stream.

## How it is configured

- **One strict redirect URI per provider,** on the application's own hostname. Proxmox is the exception, because one realm covers four nodes.
- **Only two grant types:** authorization code and refresh token.
- **TOTP on the administrator accounts,** with recovery codes stored in the password manager.
- **Local fallback logins kept** on the systems that have them, each tested in a fresh browser session and dated.

## Findings

- An OIDC login does not always link to an existing local user. Semaphore rejected a duplicate email, and Komodo created a second account.
- Fleet DM could not fetch SAML metadata from the provider URL, because the address redirected to a login page. Pasting the XML worked.
- Containers that call the provider need working internal DNS. A public fallback resolver breaks the token exchange quietly.
- An earlier version of these docs claimed more than 15 services and full MFA coverage. An audit found seven registered applications. The figures here come from that audit and the work since.

## Documentation

1. **[PROBLEM](PROBLEM.md)**: the credential sprawl this replaced.
2. **[TRADEOFFS](TRADEOFFS.md)**: why Authentik, and what it costs.
3. **[IMPLEMENTATION](IMPLEMENTATION.md)**: the original build log, including the Grafana `root_url` fix.

## Azure parallel

Each Authentik provider maps to an app registration plus an enterprise application in Entra ID. The redirect URI and signing certificate problems above appear there in the same form, which makes this useful SC-300 practice.

## Incident writeups

- [Up to Date and a Year Behind: Authentik's Frozen :latest Tag](https://github.com/timanlemvo/technical-writeups/tree/main/authentik-latest-tag-frozen-upstream)
- [The Login That Never Left the App: Fleet DM SAML and a Metadata Redirect](https://github.com/timanlemvo/technical-writeups/tree/main/fleet-saml-login-never-reached-idp)
- [Grafana OAuth SSO Failure: redirect_uri_mismatch from Unconfigured root_url](https://github.com/timanlemvo/technical-writeups/tree/main/grafana-authentik-sso-oauth-misconfiguration)

# TRADEOFFS: Authentik SSO

## Why Authentik

**Over Keycloak:** Keycloak is the enterprise standard, but its configuration overhead is high for one operator. Authentik's flow editor is easier to maintain at this scale. The cost is a smaller community and less enterprise tooling.

**Over Authelia:** Authelia offers fewer native OIDC integrations and no built-in user directory. This lab wanted a full identity provider that speaks both OIDC and SAML.

**Over a cloud provider:** Entra ID already serves the hybrid identity lab. Running the web SSO layer locally means logins keep working when the internet does not, and it gives hands-on practice with the provider side.

## What it costs

**One instance.** If Home One is down, single sign-on is down. The systems needed to repair it keep local logins for that reason.

**DNS is part of the login path.** Every application has to resolve the provider's hostname, so a resolver problem looks like an identity problem.

**Upgrades carry risk.** Each one gets a database dump and a VM backup first, then a login test per application, then a fresh test of the fallback accounts.

## What broke

**Redirect loops** from callback URLs that did not match. Grafana was the worst case, because it builds the address from a setting outside the auth section.

**Session timeouts** set too short at first, which caused constant sign-in prompts.

**Trailing slashes and email claims.** NetBox failed on an endpoint with a trailing slash. Beszel needed the email marked as verified.

## When I would reconsider

More than one person depending on it, or a need for high availability, would change the answer.

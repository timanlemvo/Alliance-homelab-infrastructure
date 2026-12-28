# Tradeoffs: Komodo and Infisical

## Komodo beside Portainer, not instead of it

**Gain:** No migration risk. Working stacks stay where they are, including the GPU stack with its deliberate restart settings.
**Cost:** Two tools to keep updated.
**The rule that makes it work:** ownership is decided when a stack is created. New stacks go to Komodo, existing ones stay in Portainer.

## Infisical instead of Komodo variables

**Gain:** The tool that deploys a stack is not also where its secrets live.
**Cost:** Each stack needs a project, an identity, and a credentials file on the host. The four steps are the same every time.

## Export before deploy instead of runtime injection

**Gain:** Works with any compose stack, with no change to the image.
**Cost:** The values exist in a root-only file on the host. A new secret needs the container recreated, not restarted.

## The free tier

Paid Infisical adds audit logs and network restrictions for identities. Pricing is per identity, and machine identities count. At 12 to 20 identities that came to roughly $250 to $460 a month for one integration, so I declined.

**What replaces it:** short token lifetimes, lockout after failed logins, one narrow project per identity, and client secrets that are removed after use where the stack allows it.

## Notify only

Diun reports new images and never applies them. The cost is manual work. The gain is that nothing changes on its own overnight.

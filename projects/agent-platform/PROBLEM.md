# Problem: An Agent That Could Not Be Trusted

## What went wrong before

The previous agent, Jocasta, did several jobs from one install. It failed in three ways:

- **It overloaded shared hardware.** A Discord call retried with no backoff. Later, an alert workflow sent it one request per event. Both ended as GPU heat, the second time at 91C.
- **It reported work it had not done.** Tool calls that never ran were described as finished. File checks showed nothing had been written.
- **Its knowledge was partly empty.** An audit found seven study-guide skills with no source material behind them.

Each failure was patched when it appeared. Patching said nothing about the failures not found yet.

## What was missing

- **A safe way to read live data.** An agent that needs fleet data would normally need a credential for every system it reads.
- **A clear split of jobs.** One agent did monitoring, documentation, and infrastructure.
- **A known starting point.** Months of accumulated configuration made old behavior hard to rule out.

## Requirements

- Rebuild with nothing carried over
- One narrow job per agent
- Live data through one authenticated door, read-only at the source
- Secrets injected at deploy time, never typed into chat or stored in a compose file
- No write actions until approval lives somewhere the model cannot reach

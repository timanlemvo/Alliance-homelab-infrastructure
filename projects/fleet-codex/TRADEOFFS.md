# Tradeoffs: Fleet Codex

## A wiki in front of Git

**Gain:** Pages get written, because the editor is easy.
**Cost:** Git is a copy, not the source. Edits made in Git would be overwritten.

## Nightly instead of live

**Gain:** One job, one commit, easy to check. No webhook delivery or retry logic.
**Cost:** The copy can be a day old, which is fine for infrastructure documentation.

## One commit for everything

**Gain:** Either every page is updated or none is, and the history is readable.
**Cost:** A single bad page can fail the whole export. That is easier to notice than a partial one.

## NetBox kept by hand

**Gain:** It records what should be there, which can be compared with what is.
**Cost:** It falls behind. It currently does, and filling it from the hypervisor is an open question.

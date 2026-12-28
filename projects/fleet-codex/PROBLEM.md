# Problem: Documentation Drift

## Wrong is worse than missing

A wiki page that was right six months ago still looks right. Nothing in a wiki shows that the system moved on.

It happened here more than once. The notes said single sign-on covered more than 15 services when the real number was seven. A comparison of the notes with the live cluster found five wrong facts in one pass.

## What was missing

- **History.** A wiki stores its pages in a database, which is hard to diff or review.
- **A reader that depends on the docs.** Without one, nobody notices when they go stale.
- **A record of decisions,** so the reason for a choice survives longer than the memory of it.

## Requirements

- Keep an editor that is pleasant to use
- Every change ends up in version control
- The pipeline proves that it worked, not only that it ran

## Context

Before using pull requests, changes could be pushed directly to `main`. Mistakes could reach main without anyone noticing.

## Decision

Nothing is pushed directly to `main`. Every change is made on a seperate branch and reviewed by someone else before it is merged into `main`.

## Consequences

- **Benefit:** Mistakes and missing documentation updates are caught before they enter `main`, and every change has a clear review record behind it.
- **Cost:** Even a small fix takes more steps and time—creating a branch, opening a pull request, waiting for a review, merging, and cleaning up the branch—instead of a single push.

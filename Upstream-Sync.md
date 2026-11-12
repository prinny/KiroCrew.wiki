# Upstream Sync

This fork tracks an active upstream project. Sync is a reviewed process, never an automatic one, and nothing is ever pushed upstream.

## Status

Both strategies below are **specified, not yet built**. The sync work is tracked in Issue #11, which is open, and the sync tooling does not exist yet. Nothing on this page describes a capability the project has today; it records the design the tooling will implement.

## Strategies (specified)

1. **Merge.** Fetch upstream and merge it into the fork's sync branch. Best for small, frequent syncs.
2. **Clean copy and reapply.** Start from a clean upstream tree and reapply the fork's recorded change set onto it. Best when upstream has restructured areas the fork touches, or when a merge would produce an unreadable conflict history.

The choice per sync will be recorded when the sync runs.

## Rules (for when the tooling lands)

- Every sync starts with a dry run and a report grouped by area.
- Conflicts follow the written conflict policy: upstream wins for code the fork has not intentionally changed; intentional fork changes are re-defended from their original research before reapplication.
- Every sync result passes the scanning pipeline before a pull request is opened.
- Sync lands by pull request, like everything else.

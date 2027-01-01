# Objectives: pm-system

**For:** Find what users of an open-source project need, throw out the weak ideas, and rank the rest.

**Who uses it:** Maintainers of open-source projects who use Claude Code.

**Won't do:** Posting, or building anything without a person's approval.

**Met when:** From a clean install, the README's 30-second demo works.

| Date | Result |
|---|---|
| 2026-12-31, before | Not working. `uv tool install ./pmkit` fails outside a clone; the plugin install command was missing; `discover` turned 49 signals into 11 items; `approve 7` is always refused because nothing was drafted first. |
| 2026-12-31, after | Terminal half works from the built 0.1.2 package: install, `discover` (49 signals, 49 items; a second run adds 0), `list`, `show`. Promote and approve also pass, using a made-up verdict and score. |

Not measured: the Claude Code half (`/plugin install`, `/pm-system:pm-run`). It uses paid model calls.

Reviewed March 31, 2027.

## What else exists

From search results only, not tried: DemandRadar MCP (ranks GitHub and Hacker News signals in SQLite),
Signal Hunter (monitors for pain points). What this project adds is the attempt to refute each idea and
the approval gate, so work goes there rather than into more sources.

## Next steps

1. Run the Claude Code half once from a clean install and record which steps fail (needs paid calls).
2. Show in `discover` output what to do next, and the strongest items first. Engagement isn't stored today.
3. Filter Hacker News results that only share the project's name; many are articles, not needs.
4. Use `gh auth token` when `GITHUB_TOKEN` is unset, so discovery doesn't hit the anonymous limit.
5. Add CI: the test suite on Linux and Windows.
6. Add a sample of real `/pm-run` output to the README.

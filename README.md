<p align="center">
  <img src="assets/header.png" alt="pm-system — a product manager that runs as a funnel" width="100%" />
</p>

# pm-system

**A product manager that runs as a funnel.** Point it at an open-source target and it
finds opportunities, tries to kill the weak ones, ranks the survivors by value-per-effort,
drafts the good ones into requirements, and waits for your approval before anything ships.

Install the CLI, in your terminal:

```bash
uv tool install pmkit          # or: pip install pmkit
```

Install the skills, inside Claude Code:

```
/plugin marketplace add dkedar7/pm-system
/plugin install pm-system@pm-system
```

## 30-second demo

No keys and no Claude Code needed for this part:

```bash
pmkit discover langchain-ai/langchain      # ingest signals → candidate opportunities
pmkit backlog list                         # what it found
pmkit backlog show 1                       # the problem, and links to where it was reported
```

## The full funnel

Inside Claude Code, this stress-tests and ranks up to 10 candidates per run, using at least
four agents for each, and stops at the gate:

```
/pm-system:pm-run langchain-ai/langchain
```

Then pick a survivor. Use an ID from the list in place of `<id>`:

```bash
pmkit backlog list --status survived --sort score
pmkit backlog show <id>                    # scores, verdicts, sources
```

```
/pm-system:pm-spec <id>                    # in Claude Code: draft the requirements
```

```bash
pmkit backlog approve <id>                 # the human gate; only a drafted item can pass
```

Once approved, ask `/pm-system:pm-run` to delegate approved opportunities.

Your backlog lives in `~/.pmkit/backlog.db`. Set `PMKIT_DB_PATH`, or pass `--db`, to use another file.

GitHub and Hacker News work without keys. Set `GITHUB_TOKEN` for higher rate limits,
`BRAVE_API_KEY` for web search and `X_BEARER_TOKEN` for X. Reddit is tried without a key and
often refuses. A source that can't be reached is skipped and named in the output.

## How it works

<p align="center">
  <img src="assets/architecture.png" alt="pm-system architecture: signals feed Discover → Stress-test → Rerank → Spec → human gate → Delegate, over one persistent SQLite backlog the funnel loops through" width="100%" />
</p>

```
discover ──► stress-test (kill-test panel) ──► rerank (RICE) ──► spec ──► [human gate] ──► delegate
   │                                                                                          │
   └──────────────────────── persistent opportunity backlog (SQLite) ◄───────────────────────┘
```

Four stages over one persistent, deduplicated backlog:

1. **Discover** — multi-source OSS signals (GitHub issues/PRs, HN, Reddit, X, changelogs,
   competitor repos, docs gaps), each candidate carrying its sources.
2. **Stress-test & rerank** — an adversarial panel tries to *refute* each candidate
   (already-solved, pain-is-rare, infeasible, won't-be-adopted); survivors are ranked by a
   RICE-style value-per-effort score.
3. **Spec** — survivors become requirements docs. Each product is tagged `agent-only` or
   `human-and-agent`; human-and-agent products are required to ship a human-first interface
   (CLI/UI/slash) with full human↔agent parity.
4. **Gated delegate** — nothing reaches implementation without your approval. On approval,
   the spec is handed to `ce-plan` / `lfg`.

## Components

| Component | Category | Surface |
|---|---|---|
| `pmkit discover` / `pmkit backlog` | human-and-agent | CLI |
| `pm-spec` (category-aware drafting) | human-and-agent | skill |
| kill-test panel, RICE reranker, delegation orchestrator | agent-only | internal |

## License

MIT

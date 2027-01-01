# Changelog

## pmkit 0.1.2 / plugin 0.1.1 (2026-12-31)

- **Fixed: `pmkit discover` merged unrelated signals.** Issues opened from the same form, and
  Hacker News or Reddit link posts, were treated as one problem. For `langchain-ai/langchain`,
  49 signals became 11 items. Each report is now its own item unless the text or title really matches.
- If you ran `discover` before, run it again: signals stuck to the wrong item come back as their own.
  The wrong links stay listed on the old item.
- Stored problems leave out issue-form checklists, comments and long code blocks.
- `pmkit backlog list --target owner/repo`.
- `/pm-system:pm-run` tests only the target you name, at most 10 candidates per run. Before, it took
  every `new` item in the backlog, whatever the target.
- The README's install and demo steps now work outside a clone of this repo.

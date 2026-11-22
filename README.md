# agentlog

Read-only local session, token, prompt-cache, and retry-loop ledger across Claude Code, Codex CLI, and Antigravity.

Built for Node.js 24+ ESM with zero runtime dependencies (`node:sqlite`, `node:fs`, `node:http`, `node:test`).

## Features

- **Incremental JSONL sync**: Streams session transcripts from Claude Code (`~/.claude/projects/**/*.jsonl`), Codex CLI (`~/.codex/sessions/**/*.jsonl`), and Antigravity (`~/.gemini/antigravity/brain/*/.system_generated/logs/transcript.jsonl`), tracking file `mtime` and byte size so repeat syncs skip unchanged files.
- **Optional `kvdiff` import**: Imports prompt-cache hit rates and wasted USD from `~/.kvdiff/kvdiff.db` in read-only mode when present, skipping cleanly if absent or using a different schema.
- **Project normalization**: Maps workspace paths under `D:\Codex\Projects\<name>` directly to `<name>`, with clean fallbacks for other repositories.
- **Retry-loop detection**: Flags sessions with `>= 3` consecutive tool/step errors or `>= 3` identical failing tool calls.
- **Aggregated CLI reports & local UI**: Group token usage, cache hit percentage, estimated USD spend, and retry loops by `project`, `harness`, `model`, or `day`, or inspect them in a zero-CDN `127.0.0.1` dark HTML dashboard.

## Requirements

- Node.js `>= 24.0.0` (uses built-in `node:sqlite`)
- Note for Windows PowerShell users: use `npm.cmd` instead of `npm` when PowerShell execution policy blocks `npm.ps1`.

## Usage

```bash
# Sync local session logs into ~/.agentlog/agentlog.db
node ./bin/agentlog.js sync

# Sync custom directories and emit JSON summary
node ./bin/agentlog.js sync \
  --claude-dir ~/.claude/projects \
  --codex-dir ~/.codex/sessions \
  --antigravity-dir ~/.gemini/antigravity/brain \
  --kvdiff-db ~/.kvdiff/kvdiff.db \
  --json

# Print 7-day spend and cache report grouped by project (default)
node ./bin/agentlog.js report --days 7 --by project

# Group by harness, model, or day, or filter to retry-loop sessions
node ./bin/agentlog.js report --by harness
node ./bin/agentlog.js report --by model --loops-only --json

# Launch read-only dark HTML dashboard on http://127.0.0.1:4322
node ./bin/agentlog.js ui --port 4322
```

## Configuration

- `--db <path>` or `AGENTLOG_DB=<path>`: Override the ledger SQLite file location (defaults to `~/.agentlog/agentlog.db`).

## Testing

```bash
node --test
```

## License

MIT

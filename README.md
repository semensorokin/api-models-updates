# api-models-updates

A weekly AI engineering update covering Anthropic, OpenAI and Google. A Claude Code scheduled task runs it every week. It records changes to models and APIs, coding agents (Claude Code, Codex, Antigravity), deprecations and pricing, and keeps a reading list of engineering and research posts.

## Layout

```
api-model-updates/
├── latest.md              # the newest report (a copy of the latest file in reports/)
├── state.json             # what the task remembers between runs
├── reports/YYYY-MM-DD.md  # one engineering report per run
└── reading/YYYY-MM-DD.md  # one reading list per run
```

### `state.json`
- `last_run`: the date of the last run, and the period it covered.
- `latest_versions`: the latest SDK, CLI and agent versions and the newest models found for each vendor.
- `open_deadlines`: upcoming shutdowns and retirements. Each one says whether it was checked against an official page.
- `open_questions`: unverified or conflicting items to check again on the next run.
- `seen_urls`: reading-list posts already covered, so they don't come up again.

## What each report contains

Each report covers only what changed since the previous run:

1. TL;DR: the 5 most important changes
2. Models and APIs, by vendor: model IDs, pricing, context windows, API and SDK changes, agent platforms, MCP
3. Coding agents: version numbers and new features
4. A table of deprecations and breaking changes, with dates and how to migrate
5. Pricing changes
6. What an AI engineer should do this week
7. Status of last week's items: unverified claims, and deadlines that moved
8. Sources, each marked official or secondary

## How it runs

Each week the task:

1. Reads `latest.md` and `state.json`.
2. Researches official sources, and marks anything taken from other sources as *unverified*.
3. Writes `reports/` and `reading/` for that date and updates `latest.md` and `state.json`.
4. Commits with the message `api-model-updates: YYYY-MM-DD` and pushes to `main`.
5. Sends a push notification with the TL;DR and the 3 most important actions.

## Requirements

- **GitHub access:** the Claude GitHub App must be installed on this repository, or the task can't push.
- **Network access:** the cloud environment's network policy must allow these domains. If they're blocked, those vendors' items come only from search snippets and GitHub.
  - `openai.com`, `platform.openai.com`, `developers.openai.com`, `cookbook.openai.com`
  - `ai.google.dev`, `cloud.google.com`, `antigravity.google`, `blog.google`, `developers.googleblog.com`, `deepmind.google`

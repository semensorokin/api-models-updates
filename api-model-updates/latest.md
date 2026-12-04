# AI Engineering Update: 2026-12-04

**Baseline run.** This is the first report, so it covers the four weeks from 2026-11-06 to 2026-12-04.

> **Coverage caveat.** This session's network allowlist blocks the official OpenAI hosts (platform.openai.com, developers.openai.com, openai.com, help.openai.com). It also blocks the official Google hosts (ai.google.dev, cloud.google.com/docs.cloud.google.com, antigravity.google, blog.google, developers.googleblog.com, deepmind.google). GitHub release pages and all Anthropic sources loaded normally.
>
> Labels used in this report:
> - **[official-search]**: text from an official domain, seen only through a search-engine snippet. The page itself was not loaded, so confirm numbers on the live page.
> - **[unverified]**: from a secondary source.
> - Items with neither label were fetched directly from an official page or an official GitHub repository.
>
> To get full coverage, add those domains to the environment's network policy.

---

## a. TL;DR: the five most important changes

1. **OpenAI shuts down `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3` and `o3-pro` on 2026-12-11, one week from today** [official-search]. Other OpenAI features shut down on 2026-11-30: `/v1/prompts` (prompt objects), the Evals API and dashboard, and Agent Builder. Self-serve fine-tuning job creation ends on **2026-12-15**; the cutoff was moved up from 2027-01-06.
2. **Anthropic released Claude Fable 5.2 (`claude-fable-5-2`) on 2026-11-09.**
   - Price is $8 input / $40 output per million tokens, down from $10 / $50 for Fable 5.1. Context window is 1M tokens and maximum output is 128K.
   - It has breaking changes: forced `tool_choice` returns a 400 error, sampling parameters (`temperature`, `top_p`, `top_k`) must be removed, and the computer-use tool must be updated.
   - **Claude Sonnet 4.5 was retired on 2026-11-30** and now returns 404. **Claude Opus 4.5 retires on 2027-01-22.**
3. **OpenAI released `gpt-6.2-astra` ($8 / $40) and `gpt-6.2-sol` ($2 / $10) on about 2026-11-17** [official-search].
   - Both have a 1.05M-token context window.
   - The Responses API now places the top-level `instructions` after `input`, which can silently hurt your prompt-cache hit rate.
   - New background completion windows (beta) cost 30–40% less than standard pricing.
4. **Google released Gemini 4 Carbon, Hydrogen and Neon and a new Decisions API between 2026-11-10 and 2026-11-18** [official-search].
   - `google-genai` v3.0.0 (Python and JS) has breaking changes: the default API version is now `v1` instead of `v1beta`, the default Python HTTP client is now httpx2, and the JS SDK needs Node 22 or later.
   - Gemini 4 Carbon's introductory price ended on 2026-11-30. It doubled to $4 / $20 per million tokens.
5. **New versions of all three coding agents.**
   - Claude Code 2.1.336 (stable channel 2.1.332) adds Code Mode, MCP skills, and changes the default for sandboxed Bash permissions.
   - Codex CLI 0.174.0 adds GPT-6.2 Sol as the default model, Cloud tasks from the CLI, and hooks that can block a tool.
   - Antigravity 2.37.0 makes Gemini 4 Neon the default model and adds `/swarm` and Dynamic Workflows.

---

## b. Models and APIs

### Anthropic (official, fetched)

**New models (2026-11-09)**

| Model ID | Input / Output per MTok | Cache read | Batch | Fast mode | Context / Max output |
|---|---|---|---|---|---|
| `claude-fable-5-2` | $8 / $40 | $0.20 | $4 / $20 | $16 / $80 (`speed: "fast"`) | 1M / 128K |
| `claude-mythos-5-2` | same as Fable 5.2 | | | | |

- **Mythos 5.2 access:** only for organizations verified through programs such as the Cyber Verification Program.
- **Fable 5.2 behavior:**
  - Adaptive thinking is always on.
  - Default effort is `high`.
  - Knowledge cutoff is June 2026.
  - It will not be retired before 2027-11-09.
- **Where to get it:** the Claude API, Claude Platform on AWS, Microsoft Foundry, and Google Cloud.
  - On Amazon Bedrock the ID is `global.anthropic.claude-fable-5-2`.
- **Breaking changes compared with Fable 5.1:**
  - A failed prefix check returns 400 when `prefix_mismatch_behavior` is unset.
  - `computer_20251124` returns 400; migrate to `computer_toolset_20260801`.
  - `tool_choice: any` and `tool_choice: tool` return 400.
  - Remove `temperature`, `top_p` and `top_k`.
  - The advisor tool must be Fable 5.2 or Mythos 5.2.
  - Thinking blocks work only within the account that created them, or a linked account.
  - 30-day data retention is required; zero data retention is not available by default.

**API and platform**

- **2026-11-12:** Claude Managed Agents can now be self-hosted. Contact your account team for access.
- **2026-11-17:** Linked billing (beta), using header `user-profiles-billing-2026-10-01`.
  - It lets customers pay for your app's usage through their own Claude organization.
  - You set `billing_policy` on each request.
- **2026-11-16 and 2026-11-23:** organization webhooks gained four new events: `external_key.failed`, `external_key.recovered`, `external_storage.failed` and `external_storage.recovered`.
- **2026-11-16:** text watermarking now covers Opus 4.6, Opus 4.5, Sonnet 4.5 and Haiku 4.5.
- **2026-11-23:** Enterprise Frontier Safeguards (beta).
  - It offers zero data retention on the most capable models.
  - Encrypted "Sealed Safety Data" is written to your own cloud bucket.
- **2026-11-13, 2026-11-30 and 2026-11-20 to 11-23:** Analytics and Compliance API changes.
  - A new projects endpoint: `GET /v1/organizations/analytics/projects`.
  - Project IDs now start with `chan_`.
  - A new `project_ids[]` filter.
  - Fixes for undercounted usage.
- **2026-12-01:** Claude Managed Agents on Amazon Bedrock (beta). It is run by AWS, billed by AWS, and access is controlled through IAM.
- **2026-12-03:** Terraform provider (beta), `anthropics/anthropic`. It manages workspaces, service accounts, Workload Identity Federation, and Managed Agents resources (agents, environments, vaults, skills).

**SDKs** (version numbers from the npm and PyPI registries)

| Package | Versions in this period | Latest |
|---|---|---|
| Python `anthropic` | 2.7.0 (Nov 9) to 2.17.0 (Dec 3) | 2.17.0 |
| TypeScript `@anthropic-ai/sdk` | 1.7.0 (Nov 9) to 1.17.0 (Dec 3) | 1.17.0 |
| `@anthropic-ai/claude-agent-sdk` (npm) | 0.3.319 to 0.3.336 | 0.3.336 |
| Python `claude-agent-sdk` | 0.2.179 to 0.2.189 | 0.2.189 |

**Context from before this period:** API version `2026-10-21` removed the sampling parameters. On the same day, major SDK versions shipped with breaking changes: Python 2.0.0, TypeScript 1.0.0 and Go 2.0.0.

**MCP:** no platform release note in this period. Web search suggests the latest spec revision is still 2026-07-28 [unverified].

### OpenAI (mostly [official-search]: official pages were blocked; SDK repos fetched from GitHub)

**New models**

| Model ID | Date | Input / Cached / Output per 1M | Context / Max output |
|---|---|---|---|
| `gpt-6.2-astra` | Nov 17 (one source says Nov 18) | $8 / $0.40 / $40 | 1.05M (922K input) / 128K |
| `gpt-6.2-sol` | Nov 17 | $2 / $0.10 / $10 | 1.05M / 128K |
| `gpt-6.2-astra-healthcare`, `gpt-6.2-sol-healthcare` (plus 6 and 6.1 healthcare variants) | Nov 24 | same as base; promotional pricing through at least Dec 31 | Responses API only |
| `gpt-live-1.1` (Live/Realtime voice) | Nov 19 | $0.05/min active, $0.02/min standby | n/a |

**GPT-6.2 pricing modifiers**

| Option | Effect on price |
|---|---|
| Batch | 50% of standard |
| Prompts over 272K input tokens | 2× input, 1.5× output |
| Fast mode | 2× standard |
| Background windows (beta) | 30% off for 2 hours, 40% off for 8 hours |

- The GPT-6.2 models have no Flex processing.
- Tool calling with GPT-6.2 requires the Responses API.

**API features**

- **Responses API with GPT-6.2 (2026-11-17)**
  - Top-level `instructions` is now placed *after* `input`. To keep it cacheable, move it into a leading developer message.
  - Reasoning items are dropped after prefix edits or identity changes. The new `input_transformations` field reports these drops.
  - New `reasoning.context` field.
  - New `configuration_update` input item, which changes the reasoning effort partway through a conversation.
- **Agents API sessions (beta), 2026-11-23 and 11-26**
  - A per-session spend cap, with status `budget_reached`.
  - `vault_ids` on sessions.
- **2026-12-03:** health alerts and monthly hard spend limits for each project API key.
  - When a key hits its limit, requests return the error `api_key_spend_limit_exceeded`.
  - Health alerts can watch error rate, cache hit rate, rate-limit use and spillover between service tiers.
- **2026-11-16:** a free CSAM image classifier for approved organizations.
- **MCP:** `connector_id` is deprecated for models released after 2026-09-01. The guide page is undated.
- **Live API MCP server configuration:** seen only in the openai-node v7.60.0 release notes [unverified in changelog].

**SDKs (fetched from GitHub)**

- **openai-python:** latest is v3.63.0 (Dec 3).
  - v3.61.0 (Nov 30) deprecated Evals and saved prompt references.
- **openai-node:** latest is v7.69.0 (Dec 3).
- **openai-agents-python:** latest stable is v0.26.2 (Dec 1).
  - v0.26.0 (Nov 24) has breaking changes: Docker `InContainerMountStrategy` mounts are rejected, and the Codex tool needs explicit grants for local images.
  - The 1.0.0 alphas (alpha.1 on Nov 20 to alpha.4 on Dec 4) are built on Codex Core. In them, `result.final_output` becomes `result.output_text`, classic code moves to `openai_agents.classic`, and `agent.run()` replaces the old Runner calls. Plan ahead for this.
- **@openai/agents (JS):** latest is 0.23.1 (Dec 1).
  - It now requires `@modelcontextprotocol/client` ^2.3.0.
  - It fixes a bug where a rejected tool call could still run after the default approval settings changed.

### Google (mostly [official-search]: official pages were blocked; SDK, ADK and CLI repos fetched from GitHub)

**New models**

| Model ID | Date | Price per 1M (input / output) | Notes |
|---|---|---|---|
| `gemini-4-carbon` | Nov 10 | $2 / $10 introductory until Nov 30, **now $4 / $20** | Frontier model, paid tier only. Context about 1M tokens [unverified]. |
| `gemini-4-hydrogen` | Nov 12 | $1.50 / $7.50, flat across 1M context | Fast model for agents and coding. GA on Agent Platform; GA on the Gemini API [unverified]. Robotics variant available. |
| `gemini-4-neon` | Nov 18 | $3 / $15 (cached input $0.15) | 1M context; 512K inside Antigravity. Default model in Antigravity. GA status unconfirmed. |
| `gemini-decision-1` | Nov 11 | $0.10 input / $0 output | New **Decisions API** (`client.decisions.create`) for closed-set choices: yes/no, multiple choice with up to 255 options, and rubric scoring. Up to 1,000 questions per input. Median latency 50–100 ms. |
| `gemini-omni-1.2-flash` | Nov 5 to 10 | $0.07/sec at 720p | Generates 15-second native video. 30% cheaper than Omni 1.1. |
| Genie 4 (world model) | ~Nov 19 [unverified] | ~$0.10/sec [unverified] | 720p at 24fps. |

**SDK: `google-genai` v3.0.0, released Nov 5–6 (Python and JS, fetched)**

Breaking changes:
- The default API version is now `v1`. The Live API, caches, and the `*-latest` aliases are only on `v1beta`; set `GOOGLE_GENAI_API_VERSION` to keep using them.
- The default Python HTTP client is now httpx2. To go back to httpx, install `google-genai[httpx]` and set `GOOGLE_GENAI_HTTP_CLIENT=httpx`.
- `CodeExecutionResultStep.result` is now a union type.
- The JS SDK needs Node 22 or later.

Later releases, up to the latest (v3.7.0, Dec 2–3):
- v3.1.0: `xhigh` thinking level.
- v3.2.0: Decisions API.
- v3.4.0: tool search.
- v3.5.0: experimental Live Interactions over WebSocket and WebRTC.
- v3.7.0: Agent Templates and `agents.update`, `stream_function_call_arguments`, and server-side tool invocations.

**Agent Development Kit (ADK) for Python (fetched): latest is v2.16.0 (Dec 3)**

- **v2.14.0:** the Environments, A2A and eval modules are now GA. Enum tool arguments now arrive as enum members, which is a breaking change.
- **v2.15.0:** adds pass@k evaluation metrics and GoogleMapsToolset, and **removes the Visual Agent Builder** from ADK Web.
- **v2.16.0:** supports google-genai 3.x. `Workflow.retry_config` can no longer be changed after it is created (breaking).

**Gemini Enterprise Agent Platform** (Vertex AI under a new name; Agent Engine is now "Agent Runtime") [official-search]

- **Agent Gateway for GKE:** preview.
- **3-legged OAuth through Agent Identity:** GA (Nov 13). ADK A2A agents can now call MCP servers on the user's behalf.
- **Autonomous agent scheduling:** GA (Nov 16). Calls on the new Deferred tier cost 50% less.
- **Gemini 3.8 Flash tuning:** GA (Nov 20).
- **Security fix (Nov 30):** a server-side request forgery (SSRF) bug in App Builder `/api-proxy`, affecting apps built before 2026-09-02.

**Gemini CLI (fetched):** latest is v0.72.0 (Dec 2).
- The A2A server now enforces bearer-token authentication.
- System MCP servers with insecure file permissions are skipped.

---

## c. Coding agents

### Claude Code (official). Latest is **2.1.336** (Dec 3); the stable channel is **2.1.332**

| Version | Date | Highlights |
|---|---|---|
| 2.1.319 | Nov 6 | MCP tasks run in the background. New setting `permissions.denyInsteadOfPrompting`. New `/claude-api latency-optimize`. |
| 2.1.321 | Nov 9 | Fable 5.2 becomes the default Fable model. |
| 2.1.323 | Nov 12 | **Code Mode** (experimental): Claude writes JavaScript that calls its tools. |
| 2.1.325 | Nov 13 | **Behavior change:** sandboxed Bash now follows the normal permission flow. Set `sandbox.autoAllowBashIfSandboxed: true` to restore the old behavior. |
| 2.1.327 | Nov 17 | `claude mcp add-json <name> -` reads the JSON from stdin. `/status` lists broken config files. |
| 2.1.328 | Nov 18 | `onFailure: "block"` option for `mcp_tool` hooks. |
| 2.1.329 | Nov 19 | `/tasks` shows scheduled tasks. **Most scheduled tasks saved by older versions must be scheduled again.** |
| 2.1.330 | Nov 20 | `/loop` and recurring tasks can run for 30 days instead of 7. More broad `rm` commands now need approval. |
| 2.1.331 | Nov 23 | Code Mode on Bedrock, Agent Platform and Foundry. `claude doctor` checks API connectivity. The `sonnet` alias now points to Sonnet 5.5 on Agent Platform and Foundry. |
| 2.1.332 | Nov 24 | Skills from MCP servers (beta), named `server:skill`. New `PreSkillShellCommand` hook. Auto mode is on by default for Sonnet 5/5.5 on third-party providers. |
| 2.1.333 | Nov 30 | `/code-review` reads a `REVIEW.md` file. You can stop one workflow agent while the others keep running. |
| 2.1.334 | Dec 1 | **Auto-compact now triggers at about 400K tokens on most 1M-context models** (rolling out). New `modelPricing` keys for cache writes. |
| 2.1.335 | Dec 2 | `claude mcp add --web` adds a server as a claude.ai connector. New `/claude-api harness-audit`. |
| 2.1.336 | Dec 3 | Enterprise Admin Console can push hooks and the status line. Custom base URLs for Bedrock, Agent Platform and Foundry. Sign-in to a Bedrock proxy through your identity provider. |

### Codex (fetched from GitHub). Latest stable CLI is **0.174.0** (Dec 4)

| Version | Date | Highlights |
|---|---|---|
| 0.167.0 | Nov 6 | Agent command center (`codex agents`). Vertex AI setup during onboarding. |
| 0.168.0 / 0.169.0 | Nov 13 | Opt-in TUI workspace for side-by-side conversations. Side-chat tabs. Cloud connection on macOS and Linux. Fix: `codex exec` now disables project config and MCP servers in untrusted directories. |
| 0.170.0 | Nov 18 | WebRTC for realtime voice. Experimental support for MCP servers with the same name across environments. |
| 0.171.0 | Nov 20 | **GPT-6.2 Sol becomes the default model.** TUI workspace on by default. `codex exec --remote`. |
| 0.172.0 | Nov 24 | Stdio MCP servers start on first use. An approval reviewer per tool. Amazon Bedrock Runtime as a provider. |
| 0.173.0 | Dec 2 | MCP connection sharing on by default. A failing PreToolUse hook can block the tool. Admins can turn off daemon updates. |
| 0.174.0 | Dec 4 | `codex --cloud` and `codex resume --cloud`. One task list for local and Cloud tasks. `codex exec` follows your configured approvals. Remote plugin archives must be signed. |

- **Codex app and Cloud** [official-search]: build 26.1120 previews CSV files as tables.
- **Dec 2:** GPT-5.6 Sol and Terra were removed from the model picker. From **Dec 23**, conversations that used them switch automatically to GPT-6.2 Sol and GPT-6.1 Terra.

### Antigravity ([official-search]). Latest app is **v2.37.0** (Nov 30); latest CLI is **v1.5.16** (Nov 24)

**App**

| Version | Date | Highlights |
|---|---|---|
| — | Nov 6 | Voice mode (blog post). |
| — | Nov 10 | Gemini 4 Carbon and `/swarm` (preview). |
| 2.32.0 | Nov 13 | **Dynamic Workflows**: parallel subagents orchestrated from Python. |
| 2.33.0 | Nov 17 | SSH to remote Linux machines. GitHub pull request status pills. |
| — | Nov 18 | Gemini 4 Neon becomes the default model. Orchestrator can use Neon to plan and Hydrogen to carry out the work. |
| 2.34.0 | — | MCP Apps support [unverified]. |
| 2.37.0 | Nov 30 | Models your plan can't use are grouped in the model selector. Thinking-effort header. Fixes to the usage panel. |

- **Nov 30 model lineup change** [unverified]: Gemini 3.8 Flash, Gemini 4 Argon and Claude Sonnet 4.6 were removed from the model selector. Opus 5.5 and Sonnet 5.5 remain.

**CLI**

- New `--agent` flag. An unknown agent is now an error: headless runs exit with code 1.
- New timeouts for MCP connections and tool calls.
- Also available in preview inside Vertex Workbench (Nov 10).

---

## d. Deprecations and breaking changes

| Date | Vendor | What | Migration |
|---|---|---|---|
| 2026-11-17 | Google | `gemini-3.1-flash-live-preview` and `gemini-2.5-flash-preview-tts` shut down [official-search] | Use `gemini-3.8-live` and `gemini-3.8-flash-tts` (or `-lite-tts`). |
| 2026-11-26 | Google | Vertex AI Extensions shut down [official-search] | Move to Agent Platform. |
| 2026-11-30 | Anthropic | **Sonnet 4.5 retired** (`claude-sonnet-4-5*` now returns 404; still available on Bedrock) | Use `claude-sonnet-5-5`; follow the migration guide. |
| 2026-11-30 | Anthropic | Fast mode removed for `claude-opus-4-8`: `speed: "fast"` now errors | Remove `speed`, or move to Opus 5.5. In Managed Agents this creates a new agent version. |
| 2026-11-30 | OpenAI | `/v1/prompts` (prompt objects) shut down [official-search] | Move prompt text into your code. |
| 2026-11-30 | OpenAI | Evals API, dashboard, Datasets and graders shut down [official-search] | OpenAI points to Promptfoo, or your own eval harness. |
| 2026-11-30 | OpenAI | Agent Builder shut down [official-search] | Use exported code with the Agents SDK, or ChatGPT Workspace Agents. ChatKit remains. |
| 2026-12-01 | OpenAI | `gpt-image-1-mini` and related image models shut down [official-search] | Use the `gpt-image-2.6` variants. |
| 2026-12-01 | Google | `gemini-2.5-pro` is automatically routed to `gemini-3.8-flash`, and `gemini-2.5-flash` to `gemini-3.5-flash-lite` (Firebase docs). **Conflicts with the deprecations page**, which still says 2.5 is served. [official-search / conflicting] | Pin a 3.x or 4.x model explicitly. |
| **2026-12-11** | OpenAI | **`gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3`, `o3-pro` shut down** [official-search] | Move to the GPT-6.2 family. The recommended replacement differs between page versions (`gpt-6.2-sol` or `gpt-6.1-sol`). |
| **2026-12-15** | OpenAI | You can no longer create new self-serve fine-tuning jobs (moved up from 2027-01-06) [official-search] | Start any final jobs before this date. |
| 2026-12-23 | OpenAI (ChatGPT and Codex, not the API) | GPT-5.6 Sol and Terra retired; conversations switch automatically | GPT-6.2 Sol and GPT-6.1 Terra. |
| 2027-01-11 | OpenAI | GPT-5.2, 5.4 and 5.4 mini with EU data residency on the fast or priority tier shut down [official-search] | Use the Standard tier, or GPT-6.2. |
| **2027-01-22** | Anthropic | **Opus 4.5 retired** (deprecated Nov 23) | Use `claude-opus-5-5`; follow the migration guide. |
| 2027-01-28 | Google | `gemini-3.7-flash` shuts down on Agent Platform. On the Gemini API it is already routed to 3.8 Flash. [official-search] | Use `gemini-3.8-flash`. |
| 2027-02-10 | OpenAI | Older `gpt-image-2` models shut down [official-search] | Use the `gpt-image-2.6` variants. |
| 2027-02-26 | OpenAI | `whisper-1` and the `gpt-4o-*-transcribe` models shut down [official-search] | Use `gpt-live-transcribe` or `gpt-transcribe`. |
| 2027-03-15 | Google | `gemini-2.5-flash-image` shuts down [official-search] | Use Gemini 3.1 Flash Lite Image. |
| 2027-04-01 | OpenAI | `gpt-5.1` and other models shut down [official-search] | Use GPT-6.2. |
| 2027-05-07 | Google | `gemini-3.1-flash-lite` shuts down [official-search] | Use a newer Flash Lite model. |

**Breaking changes in code and SDKs**

**Anthropic**
- Fable 5.2 changes: see section b.
- Claude Code 2.1.325 changed the default for sandboxed Bash permissions.
- Claude Code 2.1.329 requires most scheduled tasks to be scheduled again.

**OpenAI**
- In the Responses API, `instructions` is now placed after `input` (GPT-6.2).
- openai-agents-python v0.26.0 rejects Docker mount strategies. Its 1.0 alphas rename `final_output`.

**Google**
- `google-genai` v3.0.0 makes `v1` the default API version, switches to httpx2, and requires Node 22.
- ADK v2.14 changes how enum tool arguments arrive. ADK v2.15 removes the Visual Agent Builder.
- `thinking_level: MINIMAL` returns 400 on Gemini 3.7 and 3.8 Flash [unverified].

---

## e. Pricing changes

**Anthropic**
- Fable 5.2 costs $8 / $40, compared with $10 / $50 for Fable 5.1, a 20% cut.
- Fast mode costs $16 / $80.

**OpenAI** [official-search]
- New GPT-6.2 prices: Astra $8 / $40, Sol $2 / $10.
- Prompts over 272K input tokens pay a surcharge (2× input, 1.5× output).
- Background windows give 30% off (2 hours) or 40% off (8 hours).
- Ultrafast mode in ChatGPT Work and Codex costs 3× standard until 2027-02-28 as a promotion, then 6×.
- `gpt-live-1.1` is billed per minute: $0.05 active, $0.02 standby.

**Google** [official-search]
- **Gemini 4 Carbon doubled to $4 / $20 on Dec 1**, when its introductory price ended. Gemini 4 Argon's introductory price also ended Nov 30; its new price wasn't found.
- New prices: Hydrogen $1.50 / $7.50, Neon $3 / $15, and Decision 1 $0.10 input with free output.
- Omni 1.2 Flash video is 30% cheaper.
- The Agent Platform Deferred tier costs 50% less.
- Antigravity Business has a pay-as-you-go option with no seat fee, or $30 per seat per month.

---

## f. What an AI engineer should do this week

1. **Before Dec 11, find every call to `gpt-5*`, `o3` and `o3-pro`**, including model names stored in config, and move them to `gpt-6.2-sol` or `gpt-6.2-astra`. When you switch, move `instructions` into a leading developer message so prompts still hit the cache. Use the Responses API if you call tools.
2. **Check your Anthropic model IDs.**
   - Anything still pointing at `claude-sonnet-4-5*` has been failing since Nov 30.
   - Plan the move off Opus 4.5 before Jan 22.
   - Remove `speed: "fast"` from `claude-opus-4-8` calls.
   - Try `claude-fable-5-2` at its lower price. First remove sampling parameters and forced `tool_choice`, and update to `computer_toolset_20260801`.
3. **Pin your Gemini model IDs and the `google-genai` version.**
   - If you call `gemini-2.5-*`, check whether requests are now quietly routed to 3.x models.
   - Before upgrading to SDK v3, check that the `v1` default doesn't break your Live API, cache, or `*-latest` calls.
   - Plan for the Carbon price doubling.
4. **Start any final OpenAI self-serve fine-tuning jobs before Dec 15.** If you used the OpenAI Evals API, move those evals to Promptfoo or your own harness.
5. **Check your coding-agent settings.**
   - Claude Code: decide whether you want `sandbox.autoAllowBashIfSandboxed`, and schedule your scheduled tasks again.
   - Codex: `codex exec` now follows your configured approvals.
   - Pin the OpenAI Agents SDK below 1.0 until you are ready for the `result.output_text` rename.

---

## g. Status of last week's items

This is the first run, so there were no earlier items to follow up. These items are open and will be checked next week:

- **OpenAI GPT-6.2 launch date:** sources say Nov 17 or Nov 18. Also open: whether dated snapshot IDs exist, and which model replaces `gpt-5`.
- **Google `gemini-2.5-*` routing:** Firebase says requests are routed from Dec 1, while the deprecations page says 2.5 is still served.
- **Gemini 4 Carbon and Neon:** GA or preview status, and their official context and output limits.
- **Antigravity:** contents of v2.34 to v2.36, whether v2.38.0 exists, and the Nov 30 removal of models from the selector.
- **Genie 4:** model ID and pricing.
- **Anthropic deprecations table:** it still lists `claude-haiku-4-5-20251001` as "not sooner than Oct 15, 2026", a date already past, and gives no deprecation notice.

---

## h. Sources

### Anthropic (official, fetched)
- https://platform.claude.com/docs/en/release-notes/overview
- https://platform.claude.com/docs/en/about-claude/models/overview
- https://platform.claude.com/docs/en/about-claude/model-deprecations
- https://platform.claude.com/docs/en/about-claude/pricing
- https://platform.claude.com/docs/en/models/fable-5-2/overview
- https://www.anthropic.com/claude-fable-and-mythos-5-2
- https://www.anthropic.com/news
- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md (dates from registry.npmjs.org)
- https://platform.claude.com/docs/en/managed-agents/amazon-bedrock

### OpenAI
Official pages, seen through search snippets only:
- https://developers.openai.com/api/docs/changelog
- https://developers.openai.com/api/docs/deprecations
- https://developers.openai.com/api/docs/pricing
- https://developers.openai.com/api/docs/models/gpt-6.2-astra
- https://developers.openai.com/api/docs/models/gpt-6.2-sol
- https://developers.openai.com/api/docs/guides/latest-model
- https://developers.openai.com/api/docs/guides/spend-limits
- https://developers.openai.com/codex/changelog
- https://developers.openai.com/codex/models
- https://openai.com/index/introducing-gpt-6-2-astra-sol/
- https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api
- https://help.openai.com/en/articles/9624314-model-release-notes

Official GitHub pages, fetched:
- https://github.com/openai/codex/releases
- https://github.com/openai/openai-python/releases
- https://github.com/openai/openai-node/releases
- https://github.com/openai/openai-agents-python/releases
- https://github.com/openai/openai-agents-js/releases

Secondary, unverified: tecadmin.net and releasebot.io roundups, and community.openai.com threads.

### Google
Official pages, seen through search snippets only:
- https://ai.google.dev/gemini-api/docs/deprecations
- https://ai.google.dev/gemini-api/docs/changelog (no November entries indexed)
- https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes
- https://firebase.google.com/docs/ai-logic/models
- https://antigravity.google/docs/changelog/
- https://antigravity.google/changelog?tab=cli
- https://antigravity.google/docs/models/
- https://antigravity.google/pricing
- https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity/
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/
- https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/

Official GitHub pages, fetched:
- https://github.com/googleapis/python-genai/releases
- https://github.com/googleapis/js-genai/releases
- https://github.com/google/adk-python/releases
- https://github.com/google-gemini/gemini-cli/releases

Secondary, unverified:
- https://9to5google.com/2026/12/01/google-antigravity-argon-flash/
- https://releasebot.io/updates/google/antigravity
- https://github.com/BerriAI/litellm/pull/41201
- OpenRouter and apidog listings

# AI Engineering Update: 2026-12-15

**This report covers 2026-12-08 to 2026-12-15** (one week since the last report on 2026-12-08). It includes only what is new since then.

> **Coverage caveat (same as last run).** The network allowlist still blocks the official OpenAI and Google hosts: platform.openai.com, developers.openai.com, openai.com, ai.google.dev, aistudio.google.com, cloud.google.com, antigravity.google, blog.google, developers.googleblog.com and deepmind.google. api.github.com is also refused for repositories outside this session.
>
> Labels:
> - **[official-search]**: text from an official page, seen only in a search snippet.
> - **[unverified]**: from a secondary source.
> - No label: fetched directly from an official page or an official GitHub, npm, PyPI or Maven listing. This covers all Anthropic sources and all SDK and CLI version data.

---

## a. TL;DR

1. **OpenAI released `gpt-6.3-astra` on Dec 11** [official-search; the model ID is in openai-python 3.67.0].
   - Price per 1M tokens: $8 input, $0.40 cached input, $10 cache writes, $40 output. That is the same as GPT-6.2 Astra.
   - Context: 1.05M tokens in total, with up to 922K input and 128K output.
   - Also new on Dec 11:
     - Persistent reasoning (beta, up to 24 hours per turn)
     - a `video_read` tool
     - native audio input in Responses
     - three Healthcare model variants
   - Since Codex 0.177.3, GPT-6.3 Astra is the default model in Codex.
   - The `gpt-5*` / `o3` / `o3-pro` shutdown on Dec 11 appears to have gone ahead. **Today (Dec 15) is the last day to create self-serve fine-tuning jobs.** Save your job history, because the Fine-tuning dashboard goes away.
2. **Claude Code moved from 2.1.337 to 2.1.347. Stable is now 2.1.345 and includes all of the 2.1.339 breaking changes.** Many security defaults are now stricter:
   - Sandboxed commands can no longer read saved SSH or cloud logins.
   - On Linux the sandbox now uses the system `bwrap` and `socat`.
   - `Bash(rm *)` rules no longer cover commands run through `xargs`.
   - If `CLAUDE_CONFIG_DIR` is set, instructions in `~/.claude` stop loading.
   - TLS is stricter about which certificates it accepts.
   - In the Agent SDK (TS 0.3.347), Bash commands containing `$`, brackets and similar characters now go to `canUseTool`, and are refused if no callback is set.
   - Coming up:
     - **Claude Desktop stops accepting four gateway settings on Dec 17.**
     - **The Agent SDK will switch its MCP peer dependency to v2 in a release on or after about Dec 15.**
3. **Anthropic API: async tools (Dec 9) and the Plugins API out of beta (Dec 14).**
   - With async tools, a `tool_result` can be `status: "running"`, and the new `wait_20261101` tool lets the model wait for the result.
   - **Plugins GA is a breaking change:** `content_scan.reason` values are now snake_case (`credential_exposure`), so code comparing against the old strings stops matching without an error. In the SDKs, `set` is renamed to `update` and error types lose their `Beta` prefix.
   - In SDK 2.19 / 1.19, **streams now time out after 5 minutes without data** (it was 10).
4. **Google: Gemini 4 cache writes will cost 1.25× the input price from Jan 12** [unverified; the opt-out, `cache_control`, is confirmed in google-genai 3.9.0].
   - `gemini-4-argon` is routed to `gemini-4-carbon` from today [official-search].
   - Lyria RealTime shuts down today with no replacement [unverified].
   - The Dec 18 shutdown of the 2.5 Flash TTS preview is confirmed [official-search].
   - New image model `gemini-nano-banana-3`, GA on Agent Platform Dec 8, with an 8K output tier [official-search / unverified prices].
   - ADK Java 2.0.0 has breaking sandbox defaults.
5. **Codex CLI shipped three stable minor versions (0.175.0, 0.176.0 and 0.177.0) and is now at 0.177.4.**
   - Secondary sources report breaking changes in this range:
     - `-c` accepts only a fixed set of keys
     - `codex cloud` and `codex apply` are replaced by `codex exec --cloud`
     - plugin hooks are trusted by content hash
   - Antigravity CLI is at 1.5.31 (new `agy login`; `/codesearch` removed). Antigravity App 2.40.0 is out.

---

## b. Models and APIs

### Anthropic (official, fetched)

**Models and pricing:** unchanged. The current models are Fable 5.2 ($8/$40 per MTok), Opus 5.5 ($4/$20), Sonnet 5.5 ($2/$10) and Haiku 5.5 (from $0.10/$0.50). The newest deprecation entry is still the 2027-01-22 retirement of `claude-opus-4-5`.

**Platform release notes**

**Dec 8**
- Centralized Management is GA. Admin API keys from admin.claude.com work across every organization under the parent.
- Compliance API Activity Feed: a page can hold fewer than `limit` items, so keep paging until `has_more` is false.
- Managed Agents workload authorization grants are in beta (request access).

**Dec 9**
- **Async tools** on the Messages API:
  - A `tool_result` can be `status: "running"`, and a new wait tool (`wait_20261101`) lets the model wait for it.
  - Check whether a model supports this with `capabilities.async_tools.supported` in the Models API.
  - For Managed Agents (beta), set `async_tools: {"type":"enabled"}` on the session.
- Managed Agents custom tools get permission policies, `auto` or `always_ask`. **Responses now show `always_allow`** on custom tools that have no policy, so update `ant` before your next `ant apply`.
- **Behavior change:** Console API keys, Admin keys included, can now only view and test telemetry destinations. To change one, use the Console, `ant` signed in as an admin, or a service account's `org:admin` token.
- Admin API can read and replace the IP allowlist (beta).
- Connectors API (beta) for Compliance Access Keys.
- Microsoft Purview sensitivity labels appear in the Compliance Activity Feed.
- Security center is GA.
- Self-hosted Managed Agents can be paused.

**Dec 10**
- Admin API for project tags (beta).
- Message Batch requests now emit `anthropic.messages.create` trace spans, which include prompts and replies when Full content is on. To turn them off for a batch, send a `traceparent` header with the sampled flag unset.
- Usage and cost reports can be broken down by claude.ai project and project tag.

**Dec 11**
- The Compliance API can delete projects and their files. This also deletes the project's remote sessions.

**Dec 14**
- **The Plugins API is GA.** The `ce-plugins-2026-09-01` header is no longer needed; a request without it must send a valid `anthropic-version`.
- **Breaking:** `content_scan.reason` values now use underscores. Clients that still send the beta header get the old hyphenated values.
- Enterprise organizations can inventory plugins, publish versions from their own pipelines and control who can use each plugin.

**News:** Dec 10, "Updating the alignment and AI R&D risk assessments" (not developer-facing). There were no model announcements.

**SDKs**

| Package | Versions (date) | Notes |
|---|---|---|
| Python `anthropic` | 2.19.0 (12-09), 2.20.0 (12-10), **2.21.0** (12-14) | See below |
| TS `@anthropic-ai/sdk` | 1.19.0, 1.20.0, **1.21.0** (same dates) | Same changes as Python |
| `@anthropic-ai/claude-agent-sdk` | 0.3.340 → **0.3.347** (12-14; both `latest` and `next`) | 0.3.342–0.3.344 were not published |
| Python `claude-agent-sdk` | 0.2.191 → **0.2.194** (12-15) | Bundles CLI 2.1.347. The changelog has no entries for 0.2.179–0.2.193. |

**Python and TypeScript SDK changes**

- **2.19 / 1.19:**
  - Adds async tools types, Managed Agents `async_tools` and `permission_policy`, a cryptanalysis refusal category, and new error codes (`inference_geo_required`, `baa_confirmation_required`, `compliance_api_in_use` and others).
  - Removes the Mythos Preview model constant.
  - **A stream with no data for 5 minutes now times out.** Python raises `APITimeoutError`. TypeScript adds a `streamIdleTimeout` option; set it to `null` to turn the timeout off.
  - Python: `parsed_output` now returns falsy values such as `[]`, `0` and `False` instead of `None`.
- **2.20 / 1.20:**
  - Reports can be grouped by project tag.
  - TypeScript: the request timeout now also covers reading the response body.
- **2.21 / 1.21:**
  - Plugins and marketplaces are GA.
  - **Breaking for code that used the beta plugin APIs:**
    - Error types lose the `Beta` prefix.
    - `set` is renamed `update`.
    - The `organization_member` target is removed.
    - Fields are respelled, for example `commit_sha`.
    - `content_scan.reason` is now a snake_case enum.
  - Deprecated:
    - `id` on delete responses (use `skill_id`, `message_batch_id` and so on)
    - webhook `data.id`
    - three `delivery_health` fields
  - Adds read, update and delete for Admin API keys.
  - TypeScript: output-format helpers now keep keywords for schemas whose `type` is a list. The schema sent to the API changes, so model answers can change too.

**Agent SDK (TypeScript)**
- **0.3.340:**
  - **The `@modelcontextprotocol/sdk` v1 peer dependency is deprecated.** A 0.3.x release on or after about Dec 15 moves to `@modelcontextprotocol/server ^2.3.0` and changes the type of `createSdkMcpServer().instance`. If your app imports `@modelcontextprotocol/sdk`, add it to your own dependencies now. As of 0.3.347 the switch had not happened.
  - `acceptEdits` no longer covers `mv`.
- **0.3.345:** leaving `settingsDelivery` unset is deprecated; a future release will default it to `'initialize'`. New `/testing` entry point (alpha).
- **0.3.346:** a control message in a prompt stream now throws a `TypeError`, which ends the `query()`.
- **0.3.347, breaking:**
  - In read-only or `acceptEdits` modes, Bash commands that contain `$`, brackets, comments, assignments, newlines or non-ASCII letters now go to `canUseTool`. With `dontAsk`, or with no callback, they are refused.
  - The `SendFeedback*` types are removed.

**MCP:** no new spec revision. The latest is still 2026-07-28, in the README, docs.json and the draft schema.

### OpenAI (API [official-search]; SDKs fetched)

**New models**

| Model ID | Date | Pricing (per 1M) | Context | Notes |
|---|---|---|---|---|
| `gpt-6.3-astra` | Dec 11 | $8 input / $0.40 cached / $10 cache write / $40 output. Above 272K input: $16 / $0.80 / output **$60 or $80**; the model page and pricing page disagree | 1,050,000 total; 922K input; 128K output | Responses and Chat Completions. Batch is 0.5×, Fast is 2×. Whether Ultrafast applies to 6.3 is unclear. |
| `gpt-6.3-astra-healthcare`, `gpt-6.1-terra-healthcare`, `gpt-6-luna-healthcare` | Dec 11 | — | — | Only for eligible customers. The IDs are confirmed in the SDK. |

`gpt-6.3-astra-law` is on openai-python `main` but in no release and no announcement. Treat it as unreleased.

**API features (Dec 11) [official-search]**
- **Persistent reasoning** (beta) in Responses: the developer sets a goal and the model can work on it for up to 24 hours per turn.
- A `video_read` tool for understanding video.
- Native audio input in Responses, and audio buffering over WebSocket.
- Admin API settings for text watermarking at org and project level.
- Go and Java SDK releases.

**Agents API (from SDK changelogs, fetched)**
- Sessions can expire: set `expires_after: {anchor: "last_active_at", minutes: N}`. If expiration isn't available to you, leave the field out entirely, because even `null` is rejected.
- Subagent token usage.
- `cyber` access programs on agent sessions.
- Moderation options for image edits.

**SDKs (fetched)**

| Package | Version | Date | Notes |
|---|---|---|---|
| `openai` (Python) | 3.67.0 | 12-11 | GPT-6.3 Astra, video reads, persistent reasoning and clock tools, audio input, watermarking settings, the Healthcare models |
| | 3.68.0 / 3.69.0 / **3.69.1** | 12-12 / 12-14 / 12-14 | Session expiration; retry waits and call summaries exposed; documents two deprecated Daybreak aliases. Nothing is marked breaking. |
| `openai` (Node) | 7.72.0 → **7.74.1** | 12-09 to 12-14 | Same additions as Python. 7.74.0 flags requests that mix query parameters and request options. |
| `openai-agents` (Python) | **0.27.0** | 12-09 | Realtime tool events include the call ID. Input guardrails are now awaited in streamed runs. Mixed-provider payloads are redacted in logs. No 1.0 alpha found after alpha.5. |
| `@openai/agents` (JS) | **0.23.2** | 12-09 | Patch: dependency updates |

**News [official-search]**
- Dec 11: Introducing GPT-6.3 Astra.
- Dec 14: ChatGPT drops the separate Chat and Work tabs; "Skydive" for the macOS app; the safety post "Preserving human understanding" (see the reading list).
- Dec 8–9: product partnerships (Labcorp/Quest, Salesforce). These don't affect developers.

### Google ([official-search] unless marked; SDKs fetched)

**New models**

| Model ID | Date | Notes |
|---|---|---|
| `gemini-nano-banana-3` | Dec 8 | GA on the Agent Platform global endpoint [official-search]. On the Gemini API it is paid tier only, at $0.0336 / $0.0504 / $0.113 / $0.3402 per image for 1K / 2K / 4K / 8K, with Batch at 50% off [unverified]. Supports 8K output, layered SVG and alpha masks. |

**API and caching**
- **Gemini 4 caching:**
  - Implicit caching gets a minimum 5-minute TTL for the 95% read discount [official-search].
  - **From 2027-01-12, cache writes on Gemini 4 cost 1.25× the input price** [unverified]. Batch and Gemini 3 and older models are reportedly exempt.
  - You can opt out with `cache_control={"mode":"off"}`. This setting is in google-genai 3.9.0 (fetched).
- The docs now also appear at aistudio.google.com/docs/* [official-search].
- Managed Agents dashboard (Dec 8) [unverified].

**Agent Platform (Vertex) release notes**
- Dec 8: Nano Banana 3 GA. Token budget policies (preview) and multimodal file tools (GA) [unverified].
- Dec 9: Verify AI GA, allowlist only. It detects AI-generated images and checks C2PA credentials.
- Dec 11: context caching and order history for Provisioned Throughput, and wider availability of embedding models [unverified].
- Dec 15: agent evaluation in isolated "Harbor" sandboxes (preview) [unverified].

**Pricing found for earlier launches** [unverified]
- `gemini-4-live`: audio $3 input / $12 output, text $0.75 / $4.50.
- `gemini-4-live-translate`: $3.50 / $21 for audio.
- `genie-4`: $1.50 / $9, video output $17.50 per 1M tokens; sessions capped at 120 s.

**SDKs (fetched)**

| Package | Version | Date | Notes |
|---|---|---|---|
| `google-genai` (Python) | **3.9.0** | 12-10 | `cache_control` on GenerateContentConfig and on Interactions requests; `Agent.environment` / `AgentEnvironment`; `language_code` on transcription; sensitive fields redacted in repr |
| `@google/genai` (JS) | **3.9.0** | 12-10 | Same, plus `historyConfig` on LiveConnectConfig |
| ADK Python | **2.16.1** | 12-10 | Gemini 4 Live handling; mTLS cert and token reload |
| ADK JS | **2.6.0** | 12-10 | A2A AgentCardBuilder, ContextCacheConfig, GkeCodeExecutor, sliding-window compaction, resumable checkpoints |
| ADK Java | **2.0.0** | 12-11 | **Breaking:** ContainerCodeExecutor uses a hardened sandbox by default; YAML `config_path` rejects absolute and escaping paths; `confine-to-source-dir` defaults to true. The workflow and node APIs are now stable. |
| Gemini CLI | **0.73.0** stable (12-08); 0.74.0-preview.1 (12-15) | | MCP OAuth origin checks; ACP `session/close`; npm/npx removed from the default sandbox in the preview |

---

## c. Coding agents

### Claude Code (official). `latest` and `next` are **2.1.347**, stable is **2.1.345** (was 2.1.337 / 2.1.339 / 2.1.332)

2.1.342–2.1.344 were never published. The undated warning that auto mode's built-in safety check is ending is **still undated**.

**2.1.340 (Dec 8)**
- New `lockedEffortLevel` managed setting.
- **Deadline:** Claude Desktop stops accepting four gateway settings, such as `chatTabEnabled`, **on Dec 17**.
- Accept-edits mode now asks before every `mv`. Headless runs need a `Bash(mv *)` rule.
- Skill, command and agent frontmatter over 64 KB doesn't load.
- When a Team or Enterprise login expires, the session usually stops instead of falling back to a saved Console sign-in.
- Self-hosted runner, breaking: sessions use the cloud provider and sign-in command from `managed-settings.json`.
- Fixed the 2.1.339 bug that turned off plugins.
- Auto mode now blocks MCP browser and simulator actions that its safety check flags, even if a rule allows them.

**2.1.341 (Dec 9)**
- **Sandboxed commands no longer read saved SSH or cloud logins by default.** Use `sandbox.filesystem.allowRead` or `sandbox.credentials.preset` to change this.
- `claude -p` stops before continuing a session that belongs to another account (rolling out). Override with `--allow-account-switch`.
- Dialog key hints are now lower case, which can break scripts that match the text.
- Fixed `"defaultMode": "default"` starting sessions in auto mode.

**2.1.345 (Dec 10, now stable)**
- Failed workflows can be resumed.
- Messages that safeguards flag as cryptanalysis switch models automatically: Fable 5.2 → 5.1, Opus 5.5 → 5.
- Sign-in with Workforce Identity (Vertex) and Entra ID (Foundry).
- Hooks now receive `model` and the context window size.
- OpenTelemetry spans include the per-request cost.
- **Breaking:** invalid managed `sandbox` values can now stop startup.
- Auto mode ignores approvals from the hooks of skills, commands and agents. `sandbox.autoAllowBashIfSandboxed` no longer approves commands under auto mode.
- `/release-notes` is renamed `/changelog`.
- Fixed `npm install` on Node 18/20 installing 2.1.197.

**2.1.346 (Dec 11)**
- **Linux, breaking:** the sandbox uses the system `bwrap` and `socat`.
- Failed turns now get span status error. Check your dashboards and alerts.
- `claude -p` exits with code 1 when a skill can't build its prompt.
- `claude mcp get` redacts secrets.
- Background MCP results over 50k characters are written to a file.

**2.1.347 (Dec 14)**
- New:
  - `/eval-builder` (beta) for `/code-review`.
  - A guard against `rm` on the home folder, the disk root and top-level system folders.
  - MCP skills on Bedrock, Vertex and Foundry (beta).
  - A prompt to allow an action that auto mode blocked.
- **Breaking:**
  - If `CLAUDE_CONFIG_DIR` is set, `~/.claude` instructions stop loading.
  - TLS refuses certificates that aren't marked as a CA or are limited to another use.
  - `Bash(rm *)`-style allow rules no longer cover commands run through `xargs`.
  - In SDK apps and GitHub Actions, read-only Bash commands containing `$` or brackets now need permission.
- **Behavior:**
  - `$N` arguments take a single digit; use `$ARGUMENTS[10]` for more.
  - Bedrock, Vertex and gateways get an extra beta header (`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` turns it off).
  - The first-response timeout is 5 minutes on gateways and clouds.

### Codex (versions fetched from npm; contents [official-search] / [unverified]). `latest` is **0.177.4**, `alpha` is 0.179.0-alpha.3

| Version | Published | Contents |
|---|---|---|
| 0.175.0 | 12-09 | No notes found |
| 0.176.0 | 12-10 | `codex exec --json` reports message phases and subagent-creation events [unverified] |
| 0.176.1 | 12-11 | Hides Persistent reasoning options that aren't supported on Bedrock and Vertex, and Fast mode on Vertex |
| 0.177.0 / 0.177.1 | 12-11 | `/plugins` search in Cloud sessions |
| 0.177.3 | 12-11 | **GPT-6.3 Astra becomes the default model**, including on Bedrock and Vertex |
| 0.177.4 | 12-12 | Composer predictions no longer inherit the source turn's access program [unverified] |

There was no 0.177.2. Breaking changes reported by a secondary source for 0.175–0.177 [unverified]:
- `-c` / `--config` accepts only a fixed set of legacy keys.
- `codex cloud` and `codex apply` are removed; use `codex exec --cloud`.
- Plugin hooks are trusted by content hash.

### Antigravity

**CLI 1.5.27 to 1.5.31** (fetched; the CHANGELOG has no dates. A secondary source dates 1.5.27 to Dec 9 and 1.5.28 to Dec 10.)
- New commands: `agy login` / `agy logout`, and `/usage` in `agy acp`.
- `agy acp` accepts audio, video and PDF prompts.
- Media that a model doesn't support is replaced with a placeholder.
- Each model family gets its own default reasoning effort.
- Google Cloud pay-as-you-go and ADC sessions fetch the live model catalog.
- Orchestrator planner and executor model selection for Enterprise, Vertex and ADC.
- **`/codesearch` is removed.**
- `gemini-3.1-flash-lite-preview` is retired, and the default Flash-Lite is now `gemini-3.1-flash-lite`.

**App**
- **2.39.0** (about Dec 8) [unverified]:
  - Conversation forking, into a new worktree in Git repos.
  - Personal Gemini API keys, billed at API prices.
  - The Default and Request Review permission presets are merged into "Request Review".
- **2.40.0** (Dec 11) [official-search]:
  - SSH auto-upgrades older remote servers.
  - Remote conversations get a live browser preview and an interactive terminal.
  - Org admin policies now cover remote control, remote agents and allowed models [unverified].

**IDE:** nothing after 2.10.0. **Blog:** no December posts.

### Gemini CLI
0.73.0 stable (Dec 8): see the table in section b.

---

## d. Deprecations and breaking changes

**Model and API deadlines, new or changed**

| Date | Vendor | What | Migration |
|---|---|---|---|
| 2026-12-11 (passed) | OpenAI | `gpt-5`, `-mini`, `-nano`, `-pro`, `o3`, `o3-pro` shut down; it appears to have happened [official-search / unverified] | `gpt-6.2-sol` (for pro models, set `reasoning.mode: pro` [unverified]). Cached copies of the official page name either `gpt-6.2-sol` or `gpt-6.1-sol`, and the mini → `gpt-6.1-terra` and nano → `gpt-6-luna` mappings were not re-confirmed. Check that no calls still return 404. |
| 2026-12-14 (passed) | OpenAI | `gpt-daybreak-blue-latest` and `gpt-daybreak-red-latest` aliases retired, for orgs with an approved exception (fetched, SDK docstring) | See OpenAI's Daybreak guide |
| **2026-12-15 (today)** | OpenAI | End of new self-serve fine-tuning jobs. The Fine-tuning dashboard tab goes away, and job status and history won't be reachable [official-search] | Export job IDs, metrics and checkpoints now. Existing fine-tunes keep serving. |
| **2026-12-15 (today)** | Google | `gemini-4-argon` routes to `gemini-4-carbon`, billed at Carbon rates, and is removed from AI Studio [official-search] | Pin `gemini-4-carbon` |
| **2026-12-15 (today)** | Google | **New:** `lyria-realtime-exp` and the `BidiGenerateMusic` endpoint shut down, with no replacement [unverified] | Use non-streaming `lyria-3.5` or `lyria-3-clip-preview` |
| **2026-12-17** | Anthropic | **New:** Claude Desktop stops accepting four gateway settings, such as `chatTabEnabled` (fetched, CC 2.1.340) | Check the gateway startup warnings and remove those settings |
| 2026-12-18 | Google | `gemini-2.5-flash-preview-tts` shuts down. **Now [official-search].** Whether `gemini-2.5-pro-preview-tts` and `gemini-3.1-flash-tts-preview` go the same day is still [unverified]. | `gemini-3.8-flash-tts` or `gemini-3.8-flash-lite-tts` |
| 2026-12-23 | Google (Agent Platform) | `gemini-2.5-flash` / `-flash-lite`: **this date can't be found anywhere.** Official model pages show a retirement date of 2026-10-20 instead, possibly from a stale cache [official-search] | Assume they are already retired on Agent Platform and pin a newer model |
| 2027-01-12 | Google | **New:** Gemini 4 cache writes cost 1.25× the input price [unverified] | Set `cache_control={"mode":"off"}` (google-genai 3.9.0) when caching doesn't pay off |
| 2027-01-14 | OpenAI | **New to this list:** `gpt-4.1` and `gpt-4o` families shut down (fetched, SDK docstrings) | Move to the GPT-6.x family |
| 2027-01-20 | OpenAI | **New to this list:** `gpt-audio-mini` shuts down (fetched, SDK docstrings) | Move to a current audio model |
| 2027-01-28 | Google (Agent Platform) | **Corrected:** this is the `gemini-3.6-flash` retirement, with `gemini-4-hydrogen` as the replacement, not 3.7 Flash [official-search] | `gemini-4-hydrogen` |
| 2027-04-01 | OpenAI | `gpt-5.1`, **and `gpt-5.4-nano` too** (fetched, SDK docstrings) | GPT-6.x |
| ~2026-12-15 or later | Anthropic | Agent SDK TS changes its MCP peer dependency to `@modelcontextprotocol/server` v2 (fetched) | Add `@modelcontextprotocol/sdk` to your own dependencies if you import it |

**Breaking changes in SDKs and tools**

| Item | Change | Migration |
|---|---|---|
| Anthropic Plugins API GA / SDK 2.21 / 1.21 | `content_scan.reason` is now snake_case. `set` is renamed `update`. Error types lose the `Beta` prefix. `organization_member` is removed. | Update string comparisons, method names and `except` / `catch` blocks |
| Anthropic SDK 2.19 / 1.19 | Streams time out after 5 minutes idle. Python `parsed_output` returns falsy values instead of `None`. | For long-running tools, set `streamIdleTimeout` (TS) or the timeout (Python). Use `is None` checks. |
| Managed Agents (Dec 9) | Custom tools with no policy now show `always_allow` | Update `ant` before `ant apply` |
| Console API keys (Dec 9) | Can no longer change telemetry destinations | Use an `org:admin` service-account token |
| Claude Code 2.1.341–2.1.347 | Sandbox credential isolation; system `bwrap`/`socat` on Linux; `xargs rm` rules; `CLAUDE_CONFIG_DIR`; stricter TLS; invalid managed `sandbox` values stop startup | Install `bubblewrap` and `socat` on Linux. Check custom CA bundles. Re-test permission rules. |
| Agent SDK TS 0.3.346 / 0.3.347 | Control messages in prompt streams throw. Bash commands with `$` or brackets go to `canUseTool`. | Implement `canUseTool`, or expect these commands to be refused |
| ADK Java 2.0.0 | Hardened sandbox and path confinement on by default | Re-test code execution and YAML configs |
| Codex 0.175–0.177 [unverified] | `-c` key whitelist; `codex cloud` / `apply` removed | Use `codex exec --cloud`. Check your scripts. |
| Antigravity CLI 1.5.27–1.5.31 | `/codesearch` removed; default Flash-Lite changed | Update scripts and model pins |

**Still open from earlier reports (dates unchanged):** 2026-12-23 GPT-5.6 Sol/Terra switched automatically in ChatGPT and Codex; 2027-01-11 GPT-5.2/5.4 EU fast/priority; 2027-01-15 google-genai 529 retry; 2027-01-22 `claude-opus-4-5`; 2027-02-10 older `gpt-image-2`; 2027-02-26 `whisper-1` / `gpt-4o` transcribe; 2027-02-28 Ultrafast promo ends; 2027-03-15 `gemini-2.5-flash-image`; 2027-05-07 `gemini-3.1-flash-lite`.

---

## e. Pricing changes

- **Anthropic:** none. Async tools are now covered in the Managed Agents runtime billing section.
- **OpenAI:**
  - No list-price changes.
  - `gpt-6.3-astra` launches at the GPT-6.2 Astra price.
  - Long-context output above 272K input is either $60 or $80 per 1M; the official pages conflict.
  - A 40% "Private Inference" add-on was spotted by a price tracker (detected Dec 6) [unverified].
- **Google:**
  - **Gemini 4 cache writes go to 1.25× the input price from Jan 12** [unverified].
  - Nano Banana 3 adds an 8K tier at $0.34 per image [unverified].
  - Argon traffic is billed at Carbon rates from today.
  - Carbon's price reportedly went from $2/$10 to $4/$20 on Dec 1 [unverified].

---

## f. What an AI engineer should do this week

1. **OpenAI, today:**
   - Export your fine-tuning job history. Dec 15 is the last day to create self-serve fine-tuning jobs.
   - Check your logs for 404s from `gpt-5*` / `o3`.
   - Then evaluate `gpt-6.3-astra` against 6.2 Astra. The price is the same, so the switch costs nothing unless your evals regress.
   - Codex users are already on 6.3 by default since 0.177.3, so check that agent behavior hasn't drifted.
2. **Claude Code / Agent SDK:**
   - Before rolling out the new stable (2.1.345) or 2.1.347:
     - Install system `bwrap` and `socat` on Linux.
     - Check custom TLS CAs.
     - Re-test permission rules for `mv`, `rm` through `xargs`, and Bash commands containing `$`.
     - Check that sandboxed jobs don't depend on reading SSH or cloud logins.
   - Remove the deprecated Claude Desktop gateway settings before **Dec 17**.
   - Pin `@modelcontextprotocol/sdk` in your app before the Agent SDK moves to MCP v2.
3. **Anthropic API:**
   - Before upgrading to SDK 2.21 / 1.21, update plugin code for snake_case `content_scan.reason` and the `set` → `update` rename.
   - Long-running streaming tools may hit the new 5-minute idle timeout, so set it explicitly.
   - Consider async tools with `wait_20261101` for slow tool calls.
4. **Google:**
   - Pin `gemini-4-carbon` instead of Argon.
   - Move off `gemini-2.5-flash-preview-tts` before **Dec 18**.
   - Move off Lyria RealTime now.
   - Before Jan 12, measure Gemini 4 cache hit rates and set `cache_control={"mode":"off"}` where writes won't pay off.
5. **Codex / Antigravity scripts:** check CI that calls `codex cloud` / `codex apply` or passes arbitrary `-c` keys, and `agy` scripts that use `/codesearch`.

---

## g. Status of last week's items

| Item from 2026-12-08 | Status now |
|---|---|
| Dec 11 shutdown of `gpt-5` / `o3` | **It appears to have happened** [official-search + secondary]. The deprecations page still lists Dec 11. Cached copies disagree on the replacement name (`gpt-6.2-sol` vs `gpt-6.1-sol`). The mini/nano mappings were not re-confirmed. |
| Dec 15 fine-tuning cutoff | **Confirmed, still today.** New detail: the dashboard tab and job history go away. |
| Dec 15 Argon → Carbon routing | **Still on the official page** [official-search]. Whether it actually took effect wasn't observable from here. |
| Dec 18 TTS preview shutdowns | **Partly confirmed:** `gemini-2.5-flash-preview-tts` is official-search. The other two are still unverified. |
| Dec 23 GPT-5.6 Sol/Terra in Codex | No new official confirmation this week; secondary sources are consistent. Date unchanged. |
| Dec 23 `gemini-2.5-flash` on Agent Platform | **Not found again.** Official pages show 2026-10-20 instead. Treat the Dec 23 date as wrong. |
| 2027-01-28 Agent Platform Flash retirement | **Resolved:** it is `gemini-3.6-flash` (→ `gemini-4-hydrogen`). `gemini-3.7-flash` has no shutdown date. |
| Gemini 4 Carbon / Neon GA or preview | **GA** for paying developers (blog.google, official-search). |
| `gemini-4-live` pricing | Found, still unverified: $3 / $12 audio. |
| Genie 4 ID and pricing | Still unverified (`genie-4`, unchanged figures). |
| Gemini 4 Argon post-intro price | Moot: Argon routes to Carbon from today. |
| Antigravity v2.34–2.36 contents | Still unknown. Moved on: 2.39.0 [unverified] and 2.40.0 [official-search]. |
| Codex 0.176.0 stable contents | **Shipped Dec 10.** Partly known (see section c). 0.175.0 also shipped stable on Dec 9, after alpha.28. |
| OpenAI Agents `OpenAI-Beta: agents=v1` header | **Confirmed.** The SDK adds it automatically, and the help center FAQ says raw HTTP calls need it. The Agents API is US data residency only. |
| Claude Code auto mode safety-check end date | **Still undated.** Related auto mode tightening shipped in 2.1.340–2.1.347. |
| 2.1.339 breaking changes reaching stable | **Yes**, stable is now 2.1.345. |
| `claude-haiku-4-5` deprecation table | No change: still "not sooner than 2026-10-15". |
| `claude-mythos-preview` retirement | Still "TBA" on the deprecations page, but **the SDKs removed the model constant on Dec 9** ("remove retired Claude Mythos Preview model"). It is probably already retired; the docs haven't caught up. |
| MCP spec revision | Still 2026-07-28. |

---

## h. Sources

### Anthropic (official, fetched)
- https://platform.claude.com/docs/en/release-notes/overview
- https://platform.claude.com/docs/en/about-claude/model-deprecations
- https://platform.claude.com/docs/en/about-claude/models/overview
- https://platform.claude.com/docs/en/about-claude/pricing
- https://www.anthropic.com/news
- https://www.anthropic.com/news/risk-report-updates
- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md, plus https://registry.npmjs.org/@anthropic-ai/claude-code
- https://raw.githubusercontent.com/anthropics/anthropic-sdk-python/main/CHANGELOG.md, plus https://pypi.org/pypi/anthropic/json
- https://raw.githubusercontent.com/anthropics/anthropic-sdk-typescript/main/CHANGELOG.md, plus https://registry.npmjs.org/@anthropic-ai/sdk
- https://raw.githubusercontent.com/anthropics/claude-agent-sdk-typescript/main/CHANGELOG.md, plus https://registry.npmjs.org/@anthropic-ai/claude-agent-sdk
- https://raw.githubusercontent.com/anthropics/claude-agent-sdk-python/main/CHANGELOG.md, plus https://pypi.org/pypi/claude-agent-sdk/json
- https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/README.md

### OpenAI
Official, fetched:
- https://registry.npmjs.org/@openai/codex
- https://raw.githubusercontent.com/openai/openai-python/main/CHANGELOG.md
- openai-python `src/openai/types/shared/chat_model.py` and `types/responses/` on main
- https://raw.githubusercontent.com/openai/openai-node/master/CHANGELOG.md
- https://pypi.org/pypi/openai/json
- https://pypi.org/pypi/openai-agents/json
- https://registry.npmjs.org/@openai/agents

Official, search snippets only:
- https://developers.openai.com/api/docs/changelog
- https://developers.openai.com/api/docs/models/gpt-6.3-astra
- https://developers.openai.com/api/docs/pricing
- https://developers.openai.com/api/docs/guides/latest-model
- https://developers.openai.com/api/docs/deprecations
- https://developers.openai.com/codex/changelog
- https://openai.com/index/introducing-gpt-6-3-astra/
- https://openai.com/news/company-announcements/
- https://help.openai.com/en/articles/20001551-agents-api-beta-faq
- https://developers.openai.com/api/docs/guides/agents-api/sessions/memory-and-history

Secondary, unverified: layer3labs.io, dev.to, news.sulat.com, digitalapplied.com, orbilontech.com, redreamality.com, havoptic.com, ppcbasic.com, pricingsaas.com, community.openai.com.

### Google
Official, fetched:
- https://raw.githubusercontent.com/googleapis/python-genai/main/CHANGELOG.md
- https://raw.githubusercontent.com/googleapis/js-genai/main/CHANGELOG.md
- https://raw.githubusercontent.com/google/adk-python/main/CHANGELOG.md
- https://raw.githubusercontent.com/google/adk-js/main/core/CHANGELOG.md
- https://raw.githubusercontent.com/google/adk-java/main/CHANGELOG.md
- https://registry.npmjs.org/@google/gemini-cli
- https://raw.githubusercontent.com/google-antigravity/antigravity-cli/main/CHANGELOG.md

Official, search snippets only:
- https://aistudio.google.com/docs/caching
- https://aistudio.google.com/docs/deprecations
- https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes
- https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/model-versions
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/
- https://antigravity.google/changelog.md

Secondary, unverified: beri.net, benchlm.ai, releasebot.io, ai-tldr.dev, mubert.com, datastudios.org, ustechautomations.com, models.litellm.ai, morphllm.com, radarultra.com, havoptic.com, kingy.ai, pulseaugur, manifest.build.

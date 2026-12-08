# AI Engineering Update: 2026-12-08

**This report covers 2026-12-04 to 2026-12-08** (four days since the last report on 2026-12-04). It includes only what is new since then.

> **Coverage caveat (same as last run).** The network allowlist still blocks the official OpenAI and Google hosts: platform.openai.com, developers.openai.com, openai.com, ai.google.dev, cloud.google.com, antigravity.google, blog.google, developers.googleblog.com and deepmind.google.
>
> Labels:
> - **[official-search]**: text from an official page, seen only in a search snippet.
> - **[unverified]**: from a secondary source.
> - No label: fetched directly from an official page or an official GitHub, npm or PyPI listing. This covers all Anthropic sources and all SDK and CLI releases.

---

## a. TL;DR

1. **OpenAI shuts down `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3` and `o3-pro` on Dec 11, three days from now. The replacements are now confirmed** [official-search].
   - `gpt-5` and the pro models → `gpt-6.2-sol`
   - `gpt-5-mini` → `gpt-6.1-terra`
   - `gpt-5-nano` → `gpt-6-luna`
   - There is no automatic fallback, and fine-tunes built on these base models stop working the same day.
   - Separately, the **Dec 15** cutoff for new self-serve fine-tuning jobs is confirmed.
2. **Google: two new routing changes, one new deadline and new caching rules** [official-search].
   - **New deadline:** `gemini-4-argon` requests will **route to `gemini-4-carbon` starting Dec 15**.
   - **Confirmed:** `gemini-2.5-pro` is now served by `gemini-3.8-flash`, and `gemini-2.5-flash` by `gemini-3.5-flash-lite`. This has been the case on the Gemini Developer API since Dec 1, billed at the replacement model's price.
   - New Live models: `gemini-4-live` and `gemini-4-live-translate` (Dec 2).
   - **Caching:** Gemini 4 models support implicit caching only, not explicit caching. Evicted implicit-cache prefixes are now kept on SSD for up to 12 hours at no storage fee.
3. **Claude Code changes how headless and SDK runs fail.**
   - **2.1.337 (latest):** `claude -p` and SDK runs now **exit with code 1** (`is_error: true`) when auto mode couldn't check an action.
   - **2.1.339 (`next` channel):**
     - Binaries are now compiled ahead of time and need a stack limit of at least 540 KB.
     - The self-hosted runner has breaking config changes.
     - Fixes a bug where the first message after a pause or resume could be sent, and billed, twice.
     - Warns that the client-side safety check in auto mode is ending. Hooks that edit tool input will be affected.
4. **SDK error handling and types change at Anthropic and OpenAI.**
   - **Anthropic** `anthropic` 2.18.0 and `@anthropic-ai/sdk` 1.18.0:
     - A dropped connection now raises `APIConnectionError` everywhere.
     - Three fields are removed from beta user profiles.
   - **OpenAI** `openai-python` 3.64.0 and `openai-node` 7.70.0: a breaking type change. Reading `provider.region` on external storage now fails when the provider is a custom endpoint.
5. **Antigravity CLI 1.5.25: `PreToolUse` hooks now let the tool run when the hook itself fails** (missing binary, timeout or invalid JSON). A safety hook blocks only if it exits 0 with `{"decision":"deny"}`.
   - Antigravity App v2.38.0 is out, adding automations that keep working in the same conversation across runs.
   - The Antigravity CLI is now at 1.5.26.

---

## b. Models and APIs

### Anthropic (official, fetched)

**Models, pricing and deprecations:** nothing changed. Current models are Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5.

**Platform**
- **Dec 4: File checks for Inference hooks (beta, Claude Enterprise).** Your own security server can allow or deny files that members upload on claude.ai, before the files are stored. ([docs](https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks))
- **Dec 5: joint statement from Anthropic and OpenAI on cryptography.**
  - While testing unreleased models, both labs separately found weaknesses in some widely used cryptography.
  - NIST's post-quantum standards are not affected.
  - Both labs ask the industry to move to post-quantum cryptography quickly, and both plan to move their own systems by the first half of 2027.

**SDKs**

| Package | Version | Date | Notes |
|---|---|---|---|
| Python `anthropic` | **2.18.0** | Dec 7 | See below. |
| TypeScript `@anthropic-ai/sdk` | **1.18.0** | Dec 7 | Same changes as Python. A `0.34.0-alpha.0` is on the `alpha` tag. |
| `@anthropic-ai/claude-agent-sdk` (npm) | **0.3.337** (latest, Dec 4) / **0.3.339** (next, Dec 7) | | See below. |
| Python `claude-agent-sdk` | **0.2.190** | Dec 4 | No changelog published. |

**Changes in `anthropic` 2.18.0 and `@anthropic-ai/sdk` 1.18.0.** Nothing is labelled breaking, but these changes affect existing code:
- **Errors:** a dropped connection now raises `APIConnectionError`, and a timeout raises `APITimeoutError`.
  - This covers connections lost while reading a streamed or raw response, and failed credential requests (Workload Identity Federation, Bedrock, Vertex and saved login).
  - In Python, code that caught `httpx2`, `botocore` or `google-auth` errors must catch these instead.
  - In TypeScript, code that caught `WorkloadIdentityError` must catch these instead.
- **Beta user profiles:**
  - The SDK no longer sends a beta value by default.
  - `trust_grants`, `external_id` and `external_user_onboarded_at` are **removed**. Use `programs`, `external_user_details.reference_id` and `external_user_details.onboarded_at` instead.
  - Added: `policy_attestations` (beta header `platform-efs-attestation-2026-11-05`) and `enforcement_status`.
- **Logging:** values the API marks as sensitive now print as `REDACTED`. Auth headers are hidden in Python debug logs.

**Agent SDK (TypeScript)**
- **0.3.337:** when auto mode couldn't check an action, the run now ends with `is_error: true` and throws. To keep the old behavior, set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`.
- **0.3.339:** new `askWhenAutoModeCannotCheck` option, which sends those actions to `canUseTool` instead of refusing them.

**MCP:** no spec revision after 2026-07-28. The GitHub README still points to that schema. modelcontextprotocol.io was blocked, so this is partly verified.

### OpenAI (API changes [official-search]; SDKs fetched from GitHub, npm and PyPI)

**New models and pricing:** none found.

**API**
- **Dec 4:** organization profile and settings through the Admin API (GA). With an Admin API key you can:
  - read and change the organization name and description
  - choose which optional service tiers projects may use
  - control who can create user-owned project keys and service-account keys
- **About Dec 4–5:** Agents API memory and history (beta).
  - A memory store holds plain-text notes the agent can save and edit.
  - A history store lets the agent search earlier sessions and read their original messages.
  - You turn them on per agent or per session.
  - One secondary source says the `OpenAI-Beta: agents=v1` header is required [unverified].
- No changelog entries dated Dec 5–8 were found.

**SDKs (fetched)**

| Package | Version | Date | Notes |
|---|---|---|---|
| `openai` (Python) | **3.64.0** | Dec 5 | **Breaking (types):** external storage can now use a custom HTTPS endpoint. Check `provider.type != "custom_endpoint"` before reading `provider.region`, or you get an `AttributeError`. Also adds memory and history for beta agents, and per-model costs. |
| `openai` (Python) | 3.65.0 | Dec 5 | Usage and costs grouped by completion window. |
| `openai` (Python) | **3.66.0** | Dec 7 | Subagent token usage, moderation options for image edits, cyber access programs on agent sessions, and opt-in SDK errors on websocket connect (planned as the default in v4). |
| `openai` (Node) | **7.70.0** / **7.71.0** | Dec 5 | Same `provider.region` breaking change. Adds organization profile and policy management. |
| `openai-agents` (Python) | 0.26.2 stable (no change); **1.0.0-alpha.5** | Dec 7 | The alpha is published only as GitHub release wheels, not on PyPI. It adds Pydantic `output_type`, handoffs to subagent roles, guardrails on tool calls and final answers, `RunHooks`, steering and stopping a turn, and on-demand compaction. Coming from alpha.4, set `DOCKER_HOST` before `codex exec-server` starts, and set `inherit_env="all"` on sandboxes. |
| `@openai/agents` (JS) | 0.23.1 | | No change. |

**News**
- **Dec 3:** "How we measure alignment" [official-search]. See the reading list.
- **Dec 5:** the joint cryptography statement with Anthropic [official-search].

### Google ([official-search] unless marked; SDKs fetched)

**New models**

| Model ID | Date | Notes |
|---|---|---|
| `gemini-4-live`, `gemini-4-live-translate` | Dec 2 | Live API. They replace `gemini-3.8-live`. Pricing not found. The 131K input limit and "70+ languages" claims are [unverified]. |

**API**
- **Dec 3: Interactions API mid-conversation updates (preview, `v1beta`).** A new `system_input` step can change the system instructions, or add and remove function tools, partway through a conversation. Doing this doesn't invalidate the prompt cache. It works with Gemini 4 Carbon, Neon and Hydrogen.
- **Dec 4: durable implicit caching for Gemini 4.**
  - Evicted cache prefixes are kept on encrypted SSD for up to 12 hours, with no storage fee.
  - **Explicit caching (`cachedContents`) is not supported on Gemini 4 models.**
  - Projects with zero data retention keep in-memory caching.
- **Confirmed Gemini 4 Carbon and Neon limits** (Agent Platform model pages):
  - The context window and the maximum output are both **1,048,576 tokens**, as one shared budget for input, thinking and output.
  - One output segment is limited to 65,536 tokens when streaming and 32,768 otherwise. Longer outputs use "long decodes".

**SDKs (fetched)**
- **`google-genai` 3.8.0 (Python and JS), Dec 8:**
  - New `ImageConfig.background`, `ImageConfig.task` and `Part.image_metadata`.
  - Citations and image metadata in the Interactions API.
  - HTTP 529 errors are retried by default. The changelog says this takes effect after 2027-01-15.
  - `service_tier` appears in usage metadata.
  - No breaking changes.
- **Gemini CLI 0.72.1, Dec 7:** a patch so that cancelling a turn no longer hangs during a `web_search`. 0.73.0 is still in preview.
- **ADK:** no new releases. Python is 2.16.0, JS is 2.5.0, and Java 1.16.0 was tagged Nov 30.

**Agent Platform (Vertex) and Gemini Enterprise**
- **Dec 2:** Gemini 4 Carbon and Neon are now available in AlphaEvolve.
- **Dec 3:** new Agent Platform Workbench images no longer include the legacy Gemini CLI. Google recommends the Antigravity CLI instead.
- Two claims from a single search summary could not be found again [unverified]:
  - `gemini-2.5-flash` and `-flash-lite` deprecated on Agent Platform from 2026-12-23
  - cache-write controls arriving on 2027-01-12

---

## c. Coding agents

### Claude Code (official). Latest is **2.1.337**, `next` is **2.1.339**, stable is still **2.1.332**. Version 2.1.338 was never published.

**2.1.337 (Dec 4)**
- **Behavior change:** when auto mode couldn't check an action, `claude -p` and SDK runs now end with `is_error: true` and **exit code 1**. To keep the old behavior, set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`.
- `/plugin install <git address>` installs a plugin straight from a git address.
- Skills can run in the background, in Desktop, cloud sessions and Remote Control.
- `allowedMcpServers` no longer blocks the built-in Artifacts server; `deniedMcpServers` still does.
- Warnings and notices in the conversation now start with a `∷` mark.

**2.1.339 (Dec 7, `next` channel only)**
- **Haiku 5.5** is now in `/model` on Bedrock, Vertex and Foundry.
- **Heads-up:** new warnings say the client-side safety check in auto mode is ending for sessions that connect directly or through a gateway. These move to a server-side check. **Hooks that edit tool input will be affected.** No date has been given.
- **Breaking and behavior changes:**
  - Binaries are now compiled ahead of time. They ignore `BUN_OPTIONS` and `BUN_INSPECT`, and need a stack limit of at least 540 KB. On Linux they may not start with `vm.overcommit_memory=2` or a low `ulimit -d`.
  - Remote Control asks before turning on by default. The `disableRemoteControl` setting is read differently.
  - With the Bash sandbox behind a proxy, HTTP hooks need each hook's host listed in `sandbox.network.allowedDomains`.
  - Numeric environment variables now keep their unit: `64k` means 64000, and duration values like `60s` are ignored.
  - On Windows, temp paths use long names instead of 8.3 short names. Update hooks and permission rules that name short paths.
  - macOS computer use requires macOS 14 or later.
  - **Self-hosted runner:**
    - `--trust-workspace false` needs the host's `settings.json` filled in before you update.
    - Config mounted from a Kubernetes ConfigMap or Secret is read differently; hook scripts there need file mode `0755`.
    - Wrapper scripts must pass three new variables.
- **Fixes:**
  - The first message after a pause or resume was sometimes sent and billed twice.
  - `/btw` no longer re-pays for the whole conversation after a break.
  - Edit no longer rewrites line endings in files that mix CRLF and LF.
  - Recurring scheduled tasks no longer skip or double-fire runs.

### Codex (fetched). Stable CLI is still **0.174.0** (Dec 4)

- **0.175.0 was never released as stable.** It stopped at alpha.28.
- The 0.176.0 alphas run from alpha.1 to **alpha.39 (Dec 8)**, with empty release notes. Expect 0.176.0 stable soon.
- The Codex changelog has some undated December items [official-search]: MCP over Unix sockets in Codex Desktop, an opt-in indexed web-search default, and a fix to account refresh for new cloud sessions.
- Dec 23: the automatic switch away from GPT-5.6 Sol and Terra still stands (see section g).

### Antigravity

**CLI 1.5.17 to 1.5.26** (Nov 25 to Dec 8, fetched from the official GitHub CHANGELOG; the last report stopped at 1.5.16)

| Version | Date | Highlights |
|---|---|---|
| 1.5.17 | Nov 25 | **Security fix:** sensitive-file protections could be bypassed in Enterprise sessions. Proactive OAuth refresh. |
| 1.5.19–1.5.20 | Nov 28–29 | `agy conversations list/clean/compact`, a transcript mode, and rewind. |
| 1.5.21 | Dec 1 | `PostToolUse` hooks can return `overwriteResult` to redact tool output. Versioned skill directories load only one version. |
| 1.5.22 | Dec 2 | `agy usage` (text or JSON output). |
| 1.5.23 | Dec 3 | ACP `session/fork`. `!` bash mode in remote-agent sessions. |
| 1.5.24 | Dec 4 | `/theme`, and voice dictation in remote-agent sessions. |
| **1.5.25** | Dec 5 | **`PreToolUse` hooks fail open** when the hook errors (missing binary, timeout, invalid JSON). To block, a hook must exit 0 with `{"decision":"deny"}`. Hooks your organization requires still fail closed. **`CLI_GRAPHICS` is renamed `AGY_CLI_GRAPHICS`.** |
| **1.5.26** | Dec 8 | In `agy acp`, MCP tools load lazily by default. To load them all at startup, use `_meta.antigravity.eagerMcpServers`. HTTP MCP works in the default single-process ACP. New `/credentials`. The "request review" permission preset for remote agents is removed. |

**App v2.38.0.** The official download page confirms it exists [official-search].
- Automations can keep working in the same conversation across runs. The Automations page is split into Scheduled, Always on and Paused [official-search, changelog has no version numbers].
- A setting hides your name, email and photo while screen-sharing [unverified].
- Bring-your-own API keys for Personal plans [unverified].
- One claim that the default Flash model changed is doubtful [unverified].

**Other**
- IDE v2.10.0 (Dec 4) [official-search, contents unknown].
- Dec 3: Developers Blog post on the Antigravity extension for Eclipse [official-search].

---

## d. Deprecations and breaking changes

**New or changed this week**

| Date | Vendor | What | Migration |
|---|---|---|---|
| **2026-12-11** | OpenAI | `gpt-5` (and dated snapshots), `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3`, `o3-pro` shut down. Fine-tunes on these base models stop too. [official-search] | `gpt-5` and pro models → `gpt-6.2-sol`; for pro models, secondary sources say to set `reasoning.mode` to pro [unverified]. `gpt-5-mini` → `gpt-6.1-terra`. `gpt-5-nano` → `gpt-6-luna`. |
| **2026-12-15** | OpenAI | No new self-serve fine-tuning jobs. Confirmed; some OpenAI pages still show Jan 6. [official-search] | Start any final jobs now. Existing fine-tunes keep serving until their base model retires. |
| **2026-12-15** | Google | **New:** `gemini-4-argon` routes to `gemini-4-carbon`, and leaves AI Studio. [official-search] | Switch to `gemini-4-carbon` yourself. Before the switch, check `thinking_level`, `max_output_tokens` and client timeouts. |
| Dec 1 (confirmed) | Google | On the Gemini Developer API, `gemini-2.5-pro` is served by `gemini-3.8-flash` and `gemini-2.5-flash` by `gemini-3.5-flash-lite`, billed at the replacement's price. `gemini-2.5-flash-lite` is still served. [official-search] | Pin a 3.x or 4.x model explicitly. Your evals on 2.5 no longer describe what you're getting. |
| — | Google | Explicit caching (`cachedContents`) doesn't work with Gemini 4 models. [official-search] | Rely on implicit caching: put stable content at the start of the prompt. |
| — | Google | `gemini-3.7-flash`: on the Gemini API the deprecations page now shows shutdown "N/A", and requests route to 3.8 Flash. The 2027-01-28 date applies to Agent Platform only, and third-party trackers disagree on whether it is for 3.6 or 3.7 Flash. [official-search / unverified] | Use `gemini-3.8-flash`. |
| 2026-12-18 | Google | `gemini-3.1-flash-tts` preview and two 2.5 TTS previews shut down [unverified] | Use `gemini-3.8-flash-tts`. |
| 2026-12-23 | Google (Agent Platform) | `gemini-2.5-flash` and `-flash-lite` deprecated [unverified, couldn't be found again] | Pin a newer model. |

**Breaking changes in SDKs and tools**

| Item | Change | Migration |
|---|---|---|
| Anthropic `anthropic` 2.18.0 / `@anthropic-ai/sdk` 1.18.0 | Dropped connections and failed credential requests raise `APIConnectionError`. User-profile fields are removed. | Update `except`/`catch` blocks. Switch to `programs` and `external_user_details.*`. |
| Claude Code 2.1.337 / Agent SDK 0.3.337 | Headless runs exit 1 when auto mode couldn't check an action. | Handle the error in CI, or set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`. |
| Claude Code 2.1.339 (`next`) | Ahead-of-time binaries, a new Remote Control default, and changes to the self-hosted runner and to how env-var units are read. | Read the 2.1.339 notes before taking `next` or the next stable release. |
| `openai` Python 3.64.0 / Node 7.70.0 | `provider.region` type change. | Check `provider.type` before reading `provider.region`. |
| `openai-agents` 1.0.0-alpha.5 | `DOCKER_HOST` and `inherit_env` requirements. | Only affects you if you're on the alpha. |
| Antigravity CLI 1.5.25 | `PreToolUse` hooks fail open. `CLI_GRAPHICS` is renamed. | Make safety hooks return an explicit deny, and test them. Rename the variable. |
| Antigravity CLI 1.5.26 | ACP loads MCP tools lazily. | Opt in to eager loading if your client needs the full tool list at startup. |

**Still open from earlier reports** (dates unchanged)
- 2026-12-23: GPT-5.6 Sol and Terra switched automatically in Codex
- 2027-01-11: GPT-5.2/5.4 EU fast and priority tiers
- 2027-01-22: Claude Opus 4.5 retirement
- 2027-02-10: older `gpt-image-2` models
- 2027-02-26: `whisper-1` and `gpt-4o` transcribe models
- 2027-02-28: end of the Ultrafast promo price
- 2027-03-15: `gemini-2.5-flash-image`
- 2027-04-01: `gpt-5.1`
- 2027-05-07: `gemini-3.1-flash-lite`

---

## e. Pricing changes

- **Anthropic:** none.
- **OpenAI:** none [official-search]. The Ultrafast promo is unchanged: 3× standard through 2027-02-28, then 6×. New SDK support for grouping usage and costs by completion window (3.65.0 / 7.71.0) makes it easier to measure what the background-window discounts save you.
- **Google:**
  - Gemini 4 implicit-cache prefixes kept on SSD have no storage fee.
  - `gemini-2.5-pro` and `-flash` requests are now billed at the price of the model they are routed to [official-search].
  - The Gemini 4 Argon price after its introductory period is still not on an official page. Secondary sources say $4 / $20 [unverified]; with the Dec 15 routing to Carbon, this hardly matters.

---

## f. What an AI engineer should do this week

1. **Before Dec 11:** finish moving every `gpt-5*`, `o3` and `o3-pro` call, including model names in config files, to the confirmed replacements: `gpt-6.2-sol`, `gpt-6.1-terra` or `gpt-6-luna`. Fine-tunes on those base models stop working the same day. **Before Dec 15:** start any final self-serve fine-tuning jobs.
2. **Google:**
   - Move `gemini-4-argon` traffic to `gemini-4-carbon` before Dec 15.
   - Stop relying on `gemini-2.5-pro` and `-flash`. They are already served by 3.x models, so pin the model you actually want and re-run your evals.
   - On Gemini 4, remove any `cachedContents` code and put stable content at the start of prompts so implicit caching can work.
3. **Check your agent hooks and headless runs.**
   - **Antigravity:** `PreToolUse` safety hooks now let the tool run if the hook itself fails. Make each hook exit 0 with `{"decision":"deny"}`, and test that a hook that crashes doesn't let tools through.
   - **Claude Code:** in CI, `claude -p` can now exit with code 1 when auto mode couldn't check an action. Handle that, or set the opt-out variable.
4. **Update SDK error handling before upgrading.**
   - Anthropic 2.18.0 / 1.18.0: catch `APIConnectionError` instead of transport and auth errors.
   - OpenAI 3.64.0 / 7.70.0: guard reads of `provider.region`.
   - Pin `google-genai` 3.8.0 if you want the new image fields. Its 529 retries take effect only after Jan 15.
5. **Before the next Claude Code stable release:** read the 2.1.339 notes, especially for self-hosted runners, containers with low stack or memory limits, and any hooks that edit tool input.

---

## g. Status of last week's items

| Item from 2026-12-04 | Status now |
|---|---|
| GPT-6.2 launch date (Nov 17 or 18) | **Nov 17 confirmed** [official-search]. No dated snapshot IDs exist; the only ID is `gpt-6.2-sol`. |
| Official replacement for `gpt-5` | **Resolved: `gpt-6.2-sol`** (mini → `gpt-6.1-terra`, nano → `gpt-6-luna`) [official-search]. One stale cached snippet still names the gpt-5.6 family. |
| Dec 11 shutdown of `gpt-5` and `o3` | **Confirmed, date unchanged.** |
| Dec 15 fine-tuning cutoff | **Confirmed, date unchanged.** |
| Dec 23 retirement of GPT-5.6 Sol and Terra in Codex | **Confirmed by an official Codex changelog snippet, date unchanged.** The successor models come only from secondary sources. |
| `gemini-2.5-*` automatic routing from Dec 1 | **Confirmed** for the Gemini Developer API. The "still served" reading came from an old copy of the deprecations page. The Vertex / Agent Platform dates are still unclear. |
| Gemini 4 Carbon and Neon limits | **Confirmed:** 1,048,576-token context and output (one shared budget). Whether they are **GA or preview is still unclear**: only secondary sources say Carbon went GA on Nov 10. |
| Antigravity v2.34–2.36, v2.38.0, Nov 30 model-selector removals | **v2.38.0 confirmed.** v2.34 and v2.36 have secondary sources only; nothing was found for v2.35. Sources about the Nov 30 removals **conflict** on whether the Claude 4.6 models were removed. |
| Genie 4 model ID and pricing | Still unverified. Secondary sources agree on `genie-4` at $1.50 input, $9 text output and $17.50 video output per 1M tokens (about $0.10 per second). |
| `thinking_level: MINIMAL` returns 400 on Gemini 3.7 and 3.8 Flash | **Confirmed in practice.** The official thinking docs don't list MINIMAL for those models, and GitHub issues show the 400. Send `LOW` instead. |
| Gemini 4 Argon price after the intro period | Still unverified ($4 / $20). No longer matters much, because Argon routes to Carbon from Dec 15. |
| `claude-haiku-4-5` deprecation date already past | **No change.** The table still says "not sooner than 2026-10-15", and no deprecation has been announced. |
| `claude-mythos-preview` retirement | Still "to be announced". |
| `gemini-3.7-flash` 2027-01-28 shutdown | **Reclassified.** It has no shutdown on the Gemini API: requests route to 3.8 Flash. The date applies to Agent Platform, and sources disagree on whether it is for 3.6 or 3.7 Flash. |
| MCP spec revision | Still 2026-07-28. |

---

## h. Sources

### Anthropic (official, fetched)
- https://platform.claude.com/docs/en/release-notes/overview
- https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks
- https://platform.claude.com/docs/en/about-claude/model-deprecations
- https://platform.claude.com/docs/en/about-claude/models/overview
- https://platform.claude.com/docs/en/about-claude/pricing
- https://www.anthropic.com/news/joint-statement-cryptography
- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md (publish dates and dist-tags from https://registry.npmjs.org/@anthropic-ai/claude-code)
- https://github.com/anthropics/anthropic-sdk-python/blob/main/CHANGELOG.md
- https://github.com/anthropics/anthropic-sdk-typescript/blob/main/CHANGELOG.md
- https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md
- https://pypi.org/pypi/anthropic/json and https://pypi.org/pypi/claude-agent-sdk/json
- https://github.com/modelcontextprotocol/modelcontextprotocol (README)

### OpenAI
Official GitHub, npm and PyPI pages, fetched:
- https://github.com/openai/codex/releases
- https://registry.npmjs.org/@openai/codex
- https://raw.githubusercontent.com/openai/openai-python/main/CHANGELOG.md
- https://raw.githubusercontent.com/openai/openai-node/master/CHANGELOG.md
- https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5
- https://pypi.org/pypi/openai/json
- https://registry.npmjs.org/@openai/agents

Official pages, seen through search snippets only:
- https://developers.openai.com/api/docs/changelog
- https://developers.openai.com/api/docs/deprecations
- https://developers.openai.com/api/docs/pricing
- https://developers.openai.com/api/docs/models/gpt-6.2-sol
- https://developers.openai.com/api/docs/guides/agents-api/sessions/memory-and-history
- https://developers.openai.com/codex/changelog
- https://openai.com/index/how-we-measure-alignment/
- https://openai.com/index/joint-statement-recent-advances-cryptography/

Secondary, unverified: releasebot.io, mlq.ai, neomanex.com, digitalapplied.com, ideabro.ai and community.openai.com.

### Google
Official GitHub, npm and PyPI pages, fetched:
- https://github.com/googleapis/python-genai/blob/main/CHANGELOG.md
- https://github.com/googleapis/js-genai/blob/main/CHANGELOG.md
- https://www.npmjs.com/package/@google/gemini-cli
- https://github.com/google-antigravity/antigravity-cli/blob/main/CHANGELOG.md
- https://pypi.org/project/google-adk/

Official pages, seen through search snippets only:
- https://ai.google.dev/gemini-api/docs/changelog
- https://ai.google.dev/gemini-api/docs/deprecations
- https://ai.google.dev/gemini-api/docs/generate-content/caching
- https://ai.google.dev/gemini-api/docs/models/gemini-4-argon
- https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes
- https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/4-carbon
- https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/4-neon
- https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/thinking
- https://antigravity.google/download/
- https://antigravity.google/docs/changelog/
- https://developers.googleblog.com/bringing-google-antigravity-to-your-eclipse-ide/

Secondary, unverified: radarultra.com, ai-tldr.dev, techtimes.com, models.litellm.ai, datastudios.org, maximem.ai, GitHub issue BerriAI/litellm#37314, and discuss.ai.google.dev.

# Research notes: DeepSeek Harness (dsh), file reading, data flow, local vs cloud

Date: 2026-12-02

**Purpose:** Factual source for the `deepseek-harness/` explainer. Three kinds of evidence:

- **[run]** observed by running `@deepseek-ai/dsh` against a local mock model server
- **[src]** read from source or docs in the repository at the commit named below
- **[doc]** vendor documentation fetched on 2026-12-02, time-sensitive

**Versions:**

- DeepSeek Harness repo: https://github.com/deepseek-ai/deepseek-harness, read at `841f76d3c`
  (0.2.3-alpha.3, 2026-11-28). Claims used in the article were checked against tag
  `dsh-v0.2.2-rc.5` (2026-11-18), which is npm `latest`. MIT, "developer preview", "has not
  undergone a security audit" (SAFETY.md).
- pi-ai: `^1.3.0` in package.json, 1.3.0 in the repo lockfile; the npm install used for the captures
  resolved 1.7.0. Both versions use the same protocol for the Fireworks and Baseten DeepSeek models.
- Codex repo: https://github.com/openai/codex, `badc482` (2026-12-02).
- Claude Code: closed source, docs only (code.claude.com/docs).

---

## How the captures were made

`npm install @deepseek-ai/dsh@0.2.2-rc.5 --ignore-scripts` in a scratch folder. Isolated
`DSH_HOME` and `HOME`, `DSH_TELEMETRY_DISABLED=1`, dummy keys, empty environment otherwise.
A ~60-line Node server answered both `/v1/messages` (SSE) and `/chat/completions` (SSE) with a
fixed script: step 1 calls `grep` + `glob`, step 2 calls `read`, step 3 answers. Every request
body was logged. Test project: 4 small files, `AGENTS.md` at the root and in `src/pricing/`.
Command: `dsh --profile headless "Where is the discount logic?"`. No real provider was contacted,
so the captures show what dsh sends, not how any provider behaves.

The prompts include the long scratch path of the test project, so absolute byte counts shift a
little with path length.

## Captured turn, request sizes in bytes (Content-Length) [run]

Four requests per turn on every route: three model steps plus one session-title request.

| Route | step 1 | title | step 2 | step 3 | total |
|---|---|---|---|---|---|
| `deepseek-official`, defaults | 60,339 | 36,337 | 36,866 | 37,893 | 171,435 |
| same, session-log upload off | 30,724 | 6,722 | 31,499 | 32,506 | 101,451 |
| same, upload and package list off | 24,778 | 776 | 25,553 | 26,560 | 77,667 |
| `fireworks` | 24,434 | 906 | 25,134 | 26,144 | 76,618 |
| `baseten` | 25,278 | 822 | 25,961 | 26,906 | 78,967 |
| custom route, Chat Completions | 24,902 | 807 | 25,585 | 26,530 | 77,824 |

Field sizes, `deepseek-official`, defaults (bytes of compact JSON per field):

| Request | messages | system | tools | dsh_session_log | dsh_plugin_packages |
|---|---|---|---|---|---|
| step 1 | 1,497 | 2,993 | 20,133 | 29,596 | 5,923 |
| title | 178 | 487 | - | 29,596 | 5,923 |
| step 2 | 2,272 | 2,993 | 20,133 | 5,348 | 5,923 |
| step 3 | 3,279 | 2,993 | 20,133 | 5,368 | 5,923 |

Field sizes, third-party routes (no `dsh_*` fields on any request):

| Route | step 1 messages / system / tools | step 3 messages |
|---|---|---|
| fireworks | 1,540 / 2,867 / 19,874 | 3,250 |
| baseten | 4,298 (system inside messages) / - / 20,816 | 5,926 |
| custom | 4,284 (system inside messages) / - / 20,471 | 5,912 |

- Paths: official `/anthropic/v1/messages`; fireworks `/inference/v1/messages?beta=true`; baseten
  and custom `/chat/completions`. [run]
- Official headers include `x-deepseek-harness-user-id`, `x-deepseek-harness-session-id`,
  `x-api-key`, `user-agent: deepseek-harness/<version> (+repo url) dsh-profile/headless`. [run]
- Fireworks and Baseten requests carry `x-session-affinity: session-<uuid>`; Baseten also
  `session_id` and `x-client-request-id`. The custom route carried no session header. Same
  `user-agent` on all routes. [run]
- Title request on every route goes to the same host and model as the main turn; system prompt is
  "Create a concise title ..." plus the user's first message. [run] Inherits the route by default:
  packages/session/session-title-first-prompt-llm/README.md [src]
- With no DeepSeek key, `web_search` is absent from the tool list on third-party routes; with
  `DEEPSEEK_API_KEY` set it is present. [run]
- `web_search` on a third-party model route calls DeepSeek's Search API:
  `POST <deepseek origin>/v1/tools/search` with body
  `{"query":"half-even rounding","count":10,"need_content":false,"ori_question":"How should I round prices in the cart?"}`.
  `ori_question` is the user's own prompt, cut to 128 chars. [run], and
  packages/web/web-deepseek-api/README.md (`sendOriginalQuestion` default true) [src]
- Pointing the DeepSeek adapter at another host through `DEEPSEEK_BASE_URL` sends the `dsh_*`
  fields to that host (the mock on localhost received them). [run] "A gateway selected through
  `baseURL` receives the same values as the official endpoint."
  docs/deepseek-llm-api-wire-extensions.md [src]

- `strace -f -e trace=connect` over a whole turn on the custom route, telemetry NOT disabled and no
  DeepSeek credential: the only network connections were to the mock model server. [run]
- With `DSH_TELEMETRY_MODE` at default, feedback "release[s] the canonical prefix through that
  feedback": packages/session/session-telemetry-otel/README.md [src]

## First request, what is in it [run]

- `system`: persona line, "You are a coding agent powered by the deepseek-flash model", tool
  guidance ("Use the grep tool - not shell grep or rg ...").
- `messages[0]`: the user text, then the root `AGENTS.md` in a `<system-reminder>`, then current
  working directory + file policy + agent name in a second `<system-reminder>`.
- No file listing, repo map, git status or file content in any request before a tool asked for it.
- After `read` touched `src/pricing/discount.js`, the next request also carried
  `src/pricing/AGENTS.md` as an extra user message.
  Its wrapper says the instructions "apply to work under `src/pricing`" and "more specific
  instructions take precedence". The grep match on that file in the step before did not load it, on
  any of the four routes. Triggers are successful `read`, `write`, `edit` only
  (`FILE_TOUCH_TOOL_NAMES`, packages/context/agent-instructions/src/index.ts). [run] [src]
- Tools in the headless profile at rc.5 (24 with a DeepSeek key, 23 without): bash, create_goal, edit,
  get_goal, glob, grep, job_kill, job_list, job_output, list_agents, read, read_image,
  send_message, skill, subagent, subagent_fork, todo_write, update_goal, wait_agent, web_fetch,
  web_search, workflow, working_directory, write.

## Session log [run]

34 events (seq 0-33) for the turn on a third-party route, 38 on the official route (four extra
`delivery-accepted` events); local file `$DSH_HOME/sessions/<cwd-slug>/session-<uuid>/session.v4.jsonl.zstd`.
Order: permission/preset, sandbox/mode, approval/policy, agent/inbox/spliced, turn/start, ...,
step/start, system/message, user/message x3, request/header, request/context, session/title,
session/title-llm-request, assistant/message, tool/call x2, tool/result x2, step/end, step/start,
assistant/message, tool/call, tool/result, step/end, step/start, user/message (nested AGENTS.md),
assistant/message, step/end, turn/end. On the official route
`session-log-deepseek/delivery-accepted` events are interleaved.

- "Model-visible means logged. Every model request must be reconstructable from the log."
  docs/architecture.md [src]

## How one request is built [src] + [run]

Order in packages/core/agent-loop/src/agent.ts at rc.5: `preStep` claims input, resolves the tool
set, and runs `systemPrompt.assemble()`; the request then takes tools from the header and messages
from `session.deriveMessages()`; tool calls in the reply go to `tools.execute()`, which logs
`tool/call` and `tool/result`. Tool results therefore reach the next request through the session
log, not through prompt assembly. `additionalContexts` from tools are queued in the next-step inbox.
Permission checks run inside the tool pipeline (`tools/pre-execute`); a denied call still yields a
`tool/result` (docs/tool-execution-pipeline.md).

Compared across the three steps of the captured turn, ignoring cache markers: on
`deepseek-official`, `fireworks`, and the custom route, tool definitions and system prompt were
identical and each step's messages were the previous step's messages plus new ones. [run]

## `dsh_session_log` [src]

- Default `enabled: true`; mounted in `dsh-base`. packages/session/session-log-deepseek/src/index.ts,
  packages/bundle/base/cordis.patch.yml (both at rc.5 and HEAD)
- "may expose the Session working directory, system-prompt snapshots, user and Assistant content,
  embedded Assistant streams, failed-attempt output, tool arguments and results, compaction
  summaries, feedback, and plugin-owned events. Adapter API keys are not Session events".
  docs/deepseek-llm-api-wire-extensions.md
- Incremental: uploads the suffix after the last accepted watermark, max 8 MiB per request.
- Not model input: outside messages, system and tools; no model-input tokens.
- UI switch: Settings > General > (Data management at HEAD) > "Upload session log when using the official
  model API", description "Help improve DeepSeek models and products."
  packages/client/ui-settings-session-log/src/client/locales.ts
- "The provider-neutral LLM interface and `llm-pi-ai` do not implement these additions."

## Architecture [src]

- Everything is a Cordis plugin: model adapter, tool registry, session log, agent loop.
  docs/architecture.md
- Profiles: web, headless, sdk, sdk-minimal, acp; desktop app reserved. Bundles are patch layers;
  `dsh --profile web --dump-config` prints the tree.
- Dumps with an empty home: web 202 top-level entries (99 dsh-base, 103 dsh-web-app), headless 101
  (the same 99 ids, 2 dsh-headless). A patch replaces the whole `config`: patching
  agent-default-model with only `model` dropped `provider`. Default home is `~/.dsh`. [run]
- Plugin = module exporting `apply(ctx, config)`; `ctx` gives services, registration and events;
  `inject` lists what it waits for. docs/user/develop/basic/index.md, docs/cordis-primer.md
- `agent-instructions` listens on `agent/pre-step` (awaited, can add messages) and `tools/result`
  (then queues to the next-step inbox after `step/end`). packages/context/agent-instructions/src/index.ts
- Turned off with a patch on the custom route: no AGENTS.md in any request, model, settings, tools and
  all other messages identical. A small test plugin on the same two events was called before each of
  the 3 steps and after each of the 3 tool calls, and its message entered the first request. [run]
- The minimal preset's plugin list has no `agent-instructions`, and the root row is disabled. [run]
- Agent presets in the web profile: standard (default), ptc, minimal, cordis.
  packages/bundle/web-app/presets/*.patch.yml. Minimal drops read/write/edit/grep/glob and uses a
  persistent shell.
- Default model: `deepseek-official` / `deepseek-flash`. packages/bundle/base/cordis.patch.yml
- Step = one model request plus the tools it calls. Turn = zero or more steps.
- Web UI: host process serves http://127.0.0.1:3080, browser is a client of it. README.md,
  packages/bundle/web-app/cordis.patch.yml. Reverse proxy supported:
  docs/user/guide/public-deployments.md. SSH execution providers exist under packages/ssh
  (fs, subprocess, sandbox) and experimental environment-ssh.
- Two model adapters in base: `llm-deepseek` (API key / account) and `llm-pi-ai` (everything else),
  the second "mounted dormant: zero routes" until configured.
- Subagents run in process and inherit the parent's model unless told otherwise.
- Compaction: trigger `floor(min(W x 0.8, W - O - 65,536))`; keeps newest 16% verbatim; summary
  request goes to the latest routed model (rc.5; HEAD narrows this to the model that produced the
  latest assistant message).
  packages/compaction/compaction-basic/README.md
- Telemetry: OTel export only after explicit feedback (`FEEDBACK_ONLY`), collector
  dsh-otel-collector.deepseeksvc.com; `DSH_TELEMETRY_DISABLED` opts out. Desktop adds product
  analytics. packages/bundle/base and web-app cordis.patch.yml
- Account route: browser sign-in against platform.deepseek.com, token sent as `x-dsh-auth-token`;
  signed-in account notifications come from harness.deepseek.com. packages/account/deepseek-account

## File reading [src] + [run]

- No embedding, vector index or semantic search package in the source tree (grep over packages/).
- `AGENTS.md`/`CLAUDE.md` chain from the project root (nearest `.git`) to cwd, plus
  `$DSH_HOME/AGENTS.md` and `~/.agents/AGENTS.md`; 65,536-byte budget per chain; `*.local.md`
  overlays; nested files injected after a successful read/write/edit reaches them.
  packages/context/agent-instructions/README.md
- `@file` is path completion only: "Selecting a candidate never reads or attaches file contents;
  the model must call a filesystem tool to inspect a file." packages/context/file-reference/README.md
- `read`: 2,000 lines, 2,000 chars per line, 51,200 bytes per call; numbered lines and a footer
  with the next offset. [src: tool-fs README, read-render.ts] Verified: 5,000 short lines ->
  "(Showing lines 1-2000 of 5000. Use offset=2001 to continue.)"; 5,000
  lines of exactly 98 chars -> "(Output capped. Showing lines 1-517. Use offset=518 to continue.)"; a 6,000-char line ->
  "... (line truncated to 2000 chars)". [run]
- How each tool runs (strace, rc.5): `read` opens the file in the dsh process, no execve. `grep` and
  `glob` execve the packaged `@vscode/ripgrep` binary directly with a fixed argv, no shell and no
  bwrap. `bash` execs bwrap, then `bash -c <command>`. [run] [src: tool-fs-search search-core.ts,
  bash-local, bash-sandbox]
- Hidden and ignored files: README says both search tools include them. `buildGlobCommand` passes
  `--no-ignore --hidden` plus VCS excludes; `buildGrepCommand` passes neither. Verified: plain grep
  found 1 of 5 planted matches; `path: ".env"` found the ignored file; `include: "*"` found all 5,
  including one in `.git/`; glob listed `.env`; read opened it. [run] [src: glob.ts, grep.ts]
- `grep`: bundled ripgrep, 250 matches inline,
  2,000 bytes per line. Verified "Found 250 of 420 matches" + full result in a spill file. [run]
- `glob`: 100 paths, OLDEST first (`rg --sort=modified` is ascending). Verified with files of known
  mtimes, and "Showing 100 of 140 paths" returned the 100 oldest. [run]
- `bash`: 64,000-byte per-stream tail, then spill policy. `seq 1 60000` returned 49,931 bytes that
  start at 49334, so the beginning is lost. `seq 1 12000` (under 64,000) kept head and tail. [run]
- Spill policy: 12,500 estimated tokens inline, head and tail kept, full copy on disk; `read`
  results are exempt. packages/spill/spill-policy/README.md
- Tool-result pruner (before compaction): results over 8,192 chars keep 4,096 head + 1,024 tail.
- read-before-edit policy plugin ships `disabled: true`; the prompt asks for it, nothing enforces it.
- Reads are not confined: `read /etc/hostname` succeeded in workspace-write mode with no prompt. [run]
  "preserving the local filesystem's read behavior" packages/fs/fs-sandbox/README.md [src]
- Writes are: shell `touch` outside the workspace -> "Read-only file system"; `write` tool ->
  "[sandbox: file access denied under workspace-write mode]". [run]
- Network is not confined: `curl` from the bash tool reached a server on the host. [run] "Network and
  process visibility are outside this vocabulary." docs/subsystems/sandbox.md [src]
- Approval policy: `ask` goes to the user (fails closed if nobody can answer), `never` rejects without
  asking. docs/subsystems/approval.md [src]. The `bash` tool definition has `sandbox_permissions` for
  retrying a blocked command with a wider mode, "the retry asks the user for approval". [run]
- Sandbox runners: Linux bwrap then Landlock, macOS Seatbelt, Windows ACL; fails closed when none
  works. packages/sandbox/sandbox-local/README.md

## Web search and fetch [src]

- `web_search` provider: DeepSeek Messages search (a full model turn at
  api.deepseek.com/anthropic/v1) on DeepSeek routes, DeepSeek Search API
  (api.deepseek.com/v1/tools/search) on every other route. packages/web/web/src/index.ts
- `web_fetch` defaults to an anonymous local HTTP fetcher; DeepSeek Fetch API is opt-in.

## Third-party hosts

- 42 built-in pi-ai routes in the rc.5 source, 43 in the pi-ai 1.7.0 an npm install resolves, including `fireworks` (FIREWORKS_API_KEY,
  https://api.fireworks.ai/inference) and `baseten` (BASETEN_API_KEY,
  https://inference.baseten.co/v1). No `modal` route.
  packages/llm/llm-pi-ai/src/provider-data.generated.ts [src]
- pi-ai 1.3.0 catalog: Fireworks DeepSeek models use `anthropic-messages`
  (accounts/fireworks/models/deepseek-v4p1-flash); Baseten DeepSeek models use
  `openai-completions` (deepseek-ai/DeepSeek-V4.1-Flash and others), with
  supportsDeveloperRole false, max_tokens, thinkingFormat openai. [src: npm tarball]
- Custom route: `api`, `baseURL`, `models`, `apiKeyEnv`; `compat` for
  `supportsDeveloperRole`, `maxTokensField`, `thinkingFormat: deepseek`. docs/user/guide/providers.md
- Custom route body used `max_completion_tokens` and `store: false` by default. [run]
- Fireworks: no logging or storage of prompts/generations for open models unless opted in; memory
  only. Responses API with `store=True` (default) keeps up to 30 days.
  https://docs.fireworks.ai/guides/security_compliance/data_handling [doc]
- Baseten: Model APIs "Zero Data Retention posture"; "will not store, retain, or otherwise make a
  persistent copy of model inputs or outputs". https://www.baseten.co/security-practices/ [doc]
- Modal: Function and Web Function inputs/outputs "Up to 7 days, then deleted"; Servers, Endpoints
  and Model APIs payloads "Not stored". https://modal.com/docs/guide/security [doc]. Modal's vLLM
  example is publicly reachable (`unauthenticated=True`).
  https://modal.com/docs/examples/llm_inference [doc]

## Codex [src] `badc482` + [doc]

- No read/grep/glob tool; files are read through the shell. Prompt: "prefer using `rg` or
  `rg --files`". codex-rs/core/src/tools/handlers, protocol/src/prompts/base_instructions/default.md
- AGENTS.md root-to-cwd at start, 32 KiB default. core/src/agents_md.rs, config/src/config_toml.rs
- `WireApi` has one variant, Responses; `wire_api = "chat"` is an error.
  model-provider-info/src/lib.rs
- Requests set `store: false`. core/src/client.rs
- Remote compaction: V2 for OpenAI and Azure, Unsupported for other custom providers (local
  compaction). model-provider/src/capabilities.rs
- Web search: models with `use_responses_lite` (all but gpt-5.5 in models-manager/models.json) get no
  hosted tools (`hosted_model_tool_specs`) and use ext/web-search, which POSTs commands (search, open,
  click, find) and recent messages to `alpha/search`, on OpenAI providers only. Unknown models get
  fallback metadata with `use_responses_lite: false` and a hosted tool. Cached by default: https://learn.chatgpt.com/docs/agent-approvals-security [doc]
- Metrics exporter defaults to `statsig` (https://ab.chatgpt.com/otlp/v1/metrics, release builds),
  needs no login, follows `analytics.enabled`, default on in TUI and exec. otel/src/config.rs,
  core/src/otel_init.rs
- Analytics events return early without OpenAI auth; full events need Codex backend auth, API-key
  auth sends a subset. analytics/src/client.rs
- Sandbox policy constructors set `network_access: false`; reads cover the whole disk.
  protocol/src/protocol.rs. Version-controlled folders get workspace-write + on-request. [doc]
- `codex cloud` requires ChatGPT sign-in. cloud-tasks/src/lib.rs
- Rollouts under `sessions/` in CODEX_HOME. rollout/src/lib.rs

## Claude Code [doc]

- "Claude Code runs locally." Prompts and model outputs go over the network.
  https://code.claude.com/docs/en/data-usage
- Transcripts: plaintext JSONL under ~/.claude/projects/, 30 days by default.
- Metrics on by default on the Claude API, off on Bedrock/Vertex/Foundry; metrics never include
  code, prompts or file paths. Same page.
- Grep and Glob absent by default on macOS, Linux and WSL; Claude uses `find`/`grep` via Bash
  backed by embedded bfs and ugrep. Read: 25,000 tokens per call, 256 KB whole-file limit.
  https://code.claude.com/docs/en/tools-reference
- WebSearch runs on Anthropic's backend, not configurable, not on Bedrock. WebFetch sends the
  hostname to api.anthropic.com for a safety check on every provider. Same + data-usage page.
- CLAUDE.md ancestors at launch, subdirectories on demand. https://code.claude.com/docs/en/memory
- Anthropic "doesn't support routing Claude Code to non-Claude models through any gateway".
  https://code.claude.com/docs/en/llm-gateway
- Sandbox off by default; when on, writes limited, most reads allowed, network via allowlist proxy.
  https://code.claude.com/docs/en/sandboxing
- Cloud sessions: Anthropic-managed VM by default, or an organization's self-hosted environment; repo cloned (or bundled and uploaded), claude.ai account
  required, not available on third-party providers.
  https://code.claude.com/docs/en/claude-code-on-the-web

## Full fact check, 2026-12-03

Every claim in the article was checked again, against rc.5 code rather than READMEs, or by running it.
Runs used a network namespace with no outside access, so nothing could reach a provider. New facts:

- No provider account or real key was used for any number. Provider base URLs pointed at a local mock.
- `apply` is not universal: `tools`, `session`, `system-prompt`, `agent-loop` export Service classes. [src]
- `agent-instructions` listens on three events. `tools/result` only records the touched file; the check
  runs after `step/end` (`session/event`). [src]
- Title: `session-title` reacts to `user/message`; `session-title-llm` makes the model request. [src]
- Personal instruction files are `AGENTS.md` only (`~/.dsh`, `~/.agents`); project files include
  `AGENTS.local.md` and `CLAUDE.local.md`; without `.git` only the working directory is checked. [run]
- A `/name` token in user input loads a skill body without the model. tool-skill/src/index.ts [src]
- `read`: the 2,000-character limit cuts a line and continues; 51,200 bytes counts file text without line
  numbers; the footer sits before a closing `</content>` tag. All four Figure 4 presets match. [run]
- `write` reaches the real `/tmp`; on Linux with bwrap a shell command gets a private empty `/tmp`. [run]
- Compaction keeps `floor((window - reserved output) x 0.16)` tokens of recent messages. [src]
- pi-ai also has a `deepseek` provider. A turn through it carried no `dsh_*` fields. [run]
- A DeepSeek key with another route selected caused no connection to DeepSeek in a headless turn. [run]
- With its real address the DeepSeek API-key route also follows `GET /models`. [src]
- Web profile turn, custom route: 41,503 / 807 / 42,186 / 43,131 bytes, 31 tools. Adds time and time zone,
  skill catalog, install path ("implementation checkout"), and GUI URL. Connected to the mock only. [run]
- web_search on other routes uses the DeepSeek API key, then the account sign-in. [src]
- The `deepseek-official` capture itself used DEEPSEEK_BASE_URL, so Figure 5's first and last routes are
  the same capture.

## External review, 2026-12-03

Five findings from a second reviewer, each checked against rc.5:

- `grep`/`glob` `meta` is logged and goes out in `dsh_session_log`. The spill policy shrinks only `content`.
  `searchMetaMaxBytes` (64 KiB) drops trailing files but never the last one. DeepSeek route, 250 matches in
  50 files: model shown 154, meta held 185, 96 of them not shown. 250 in one file: model shown 25, meta held
  all 250 (486 KB). [run] tool-fs-search/src/presentation.ts [src]
- Feedback on the custom route, web profile: no OTLP request before `/feedback`, then one of 93,766 bytes
  with the question, file contents, and nested AGENTS.md. Sent to a local collector. [run]
- Shell spill cap is 64 MiB per stream: 60,000,000 bytes was saved, 70,000,000 gave "full output:
  (unavailable)". Spill failures are best effort. subprocess-local/src/output.ts [run] [src]
- Notification polling: 600,000 ms initial delay, then the server's value, independent of turns and tab
  visibility. ui-account-notifications [src]
- `ori_question` is only in the Search API payload. Messages search sends "Perform a web search for the
  query: ...". web-search-deepseek/src/provider.ts [src]

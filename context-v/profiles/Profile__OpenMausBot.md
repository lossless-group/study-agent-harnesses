---
name: OpenMausBot Profile
title: "OpenMausBot — Profile"
slug: openmausbot
upstream: https://github.com/milind-soni/OpenMausBot
site: https://mausbot.com/
docs: https://docs.openmausbot.com/docs
license: "Apache-2.0, except enterprise/ (source-available OpenMausBot Enterprise License)"
maintainer: Milind Soni / Supamaus Software Private Limited
study: studies/agent-harnesses
profile_path: studies/agent-harnesses/openmausbot
profile_kind: harness of harnesses — Electron + React chat app over one local Node server that drives the claude, codex, grok, pi and other agent CLIs as "bots"
pinned_sha: 238f2c67eae3018c17ee4ac2431f7a818d279fff
pinned_version: "v0.1.187 (release tag, 2026-11-29)"
date_created: 2026-11-29
date_modified: 2026-11-29
date_authored_initial_draft: 2026-11-29
date_authored_current_draft: 2026-11-29
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
at_semantic_version: 0.0.0.1
site_uuid: 9743d7da-c165-45d0-8823-01f69e22ab04
hex_code: 9livho
lede: >-
  OpenMausBot doesn't run a model loop of its own. It drives the claude, codex and grok CLIs you
  already have, wraps every MCP server in its own stdio gate, and treats each agent as a contact in
  a chat app.
summary: >-
  Source-cited profile of OpenMausBot (MausBot), an open-source Grok Bot alternative with about 29k stars.
  One server on 127.0.0.1 spawns each engine's own CLI per thread: Claude Code over stream-json, Codex
  over its app-server JSON-RPC, and others including Pi and ACP engines. Their native events are normalized
  into one RuntimeEvent stream, logged per thread as redacted NDJSON. State lives in ~/.openmausbot:
  per-bot MEMORY.md plus topic files under a 200-line / 24 KB load budget, with capture, "dream" and
  tidy upkeep passes and an undo journal; skills symlinked into each engine's native skills folder; and a
  /learn command plus a background skill review ported from Hermes Agent. Every MCP server runs behind
  an mcp-gate proxy that filters tools by an allow/deny scope, trims results to 8,000 characters and adds a
  query_result tool for what was cut. The most relevant entry in this study for the cross-product shell plan.
status: Reference
publish: true
type: Profiles
tags:
  - Harness
  - Multi-Agent
  - MCP
  - Skills
  - Memory
  - Local-First
---

# OpenMausBot — Profile

A profile of OpenMausBot as pinned in this study (`studies/agent-harnesses/openmausbot/`, shallow, at `238f2c6`, release `v0.1.187`, 2026-11-29). Paths are relative to that directory. It's a TypeScript pnpm workspace: `server/` (835 non-test files, flat), `src/` (React 19 UI), `electron/`, `shared/` wire types, `packages/`, `relay/` and `companion/` for the phone apps, and `evals/`. The marketing site is mausbot.com and the docs are docs.openmausbot.com. The project was called OpenGrokBot until recently, and `server/config.ts:680` still reads the legacy `~/.opengrokbot` folder.

Fetch it with `git submodule update --init --depth 1 openmausbot`. The full history is over 700 MB.

## TL;DR

- **What it is.** A desktop "messaging app" where every chat is an agent ("bot"), each with its own engine, model, memory, skills, connected apps and computer (a cloud VM, a local VM, or opt-in control of the host). `README.md` pitches it against Grok Bot, Meta Muse, OpenAI dots and Cue by Manus.
- **It's a harness of harnesses.** "Bots run on the `claude`, `codex`, and `grok` CLIs installed on your own machine — your existing logins and subscriptions … no proxy in the middle" (`README.md`, "Why"). It has no agent loop of its own for those engines. API-key engines such as OpenAI-compatible, Ollama, OpenRouter and Mistral do get an in-house loop (`server/drivers/openai-chat*.ts`).
- **One local server.** "One small harness server on `127.0.0.1` owns every agent process" and keeps transcripts, keys and events in `~/.openmausbot` (`README.md`; `server/config.ts:679-682`).
- **License.** Apache-2.0, relicensed from MIT with all prior contributors' consent (`NOTICE:4-6`). Everything under `enterprise/` is source-available under its own license, and "delete the folder and what remains is the open-source edition" (`LICENSING.md`).

**One sentence:** *OpenMausBot is the cross-engine shell we were planning to build: one driver contract over many agent CLIs, per-bot memory and skills as files on disk, and an MCP proxy that scopes and trims every tool call.*

## Study checklist

### Engines: one contract, many CLIs

- `server/contracts.ts:677-696` defines `ProviderDriver`: decode or default config, a model catalog, an optional `install` for a local binary, and `create()` returning a `ProviderInstance`. `ProviderAdapter.capabilities` (`:261+`) is a long list of flags such as `agentsMcp`, `computerMcp`, `composioMcp`, `browserMcp`, `queueing` (steer mid-turn) and `effortLevels`. The rule that governs them is in the comment at `:265`: "never tell a bot about tools its driver cannot mount."
- **Claude Code**, `server/drivers/claude.ts:1-2`: "Claude Code over stream-json both ways: prompt on stdin, one retained CLI process per thread, each turn settled by the CLI's own `result` frame." It spawns with `--output-format stream-json --input-format stream-json --verbose` (`:893-895`), a per-turn `--mcp-config` (`:1042`), `--append-system-prompt-file` (`:1150`) and `--resume <sessionId>` (`:1212`). The system prompt is refreshed every turn because `--resume` keeps the old one (`:929`).
- **Codex**, `server/drivers/codex.ts:10-11`: "The `codex` CLI headless over its app-server JSON-RPC (NDJSON on stdio)… resumeCursor is the codex thread id." MCP servers are mounted as `-c mcp_servers.<name>.*` overrides on the `app-server` argv (`:437`, `:481-491`).
- **Others.** `pi.ts` with `pi-rpc.ts` and `pi-mcp-extension.ts`, `grok.ts`, `antigravity*.ts`, and an `acp/` folder for Agent Client Protocol engines. The marketing site also lists Cursor, Kimi, Droid, OpenCode, Qwen and Hermes as engines.
- **Provenance.** Much of the driver and event plumbing is adapted from **T3 Code** (MIT, T3 Tools Inc.). `server/harness/bus.ts:1` reads "port of upstream's ProviderService fan-in + EventNdjsonLogger tee, minus Effect", and `NOTICE:8-27` lists the other borrowed pieces.

### File organization (`~/.openmausbot/`)

| Path | What | Source |
|---|---|---|
| `config.json`, `bots.json`, `groups.json`, `routines.json` | app, roster and automation config | `server/config.ts`, `server/store.ts` |
| `messages.db` | chat history in `node:sqlite` (`messages`, `thread_state`, `chat_followups`, `command_receipts`, `notification_log`) | `server/message-db.ts:4`, `:20`, `:52-96` |
| `events/<threadId>.ndjson` | the normalized runtime event log, one file per thread | `server/config.ts:681`; `server/harness/bus.ts:307-309` |
| `native/` | each engine's raw native log tee | `server/config.ts:682` |
| `workspaces/<botId>/` | the bot's private working folder; holds `MEMORY.md` and `memory/` | `docs/memory.md` |
| `skill-state/<botId>/` | per-bot skill manifest | `server/skills.ts:181`, `:320-323` |
| `providers/`, `attachments/`, `tool-results/` | engine homes, uploads, MCP output spilled to disk | `server/*.ts` (`join(DATA_DIR, …)`) |

Files are written atomically with `0600` permissions (`server/atomic.ts`), and credential-shaped text is redacted before it reaches disk, both in the event log (`bus.ts:212-213`) and in memory (`docs/memory.md`, "Where it lives").

### Tracing

`server/harness/bus.ts` is a fan-in bus. Every driver publishes `RuntimeEvent`s, and the bus queues each event before delivering it so the log keeps publication order (`:202-209`). A terminal event flushes the thread's log to `events/<threadId>.ndjson` (`:307-309`), and the file is capped by `thread-log-rotation.ts`. The engine's own native log is teed separately (`flushNativeLog`, `:206`). The redaction comment explains the reason for it: "People paste this log into bug reports" (`:212`). There is also an `evals/` tree (golden, scenarios, scorers, tool-choice, skill-bench, dream) for scoring harness behaviour offline.

### Memory across sessions

This is the most developed part of the codebase. `docs/memory.md` is the spec, and the code is spread across `server/memory-*.ts`.

- **Shape.** `workspaces/<botId>/MEMORY.md` loads into every turn. `memory/<topic>.md` files are read on demand, and only their names and frontmatter are listed (at most 40 topics or 2,000 characters). There is also `memory/archive.md`, a daily log at `memory/log/YYYY-MM-DD.md`, and, for bots with many conversations, `memory/threads/<conversationId>.md`.
- **Hard budget.** `MEMORY_MAX_LINES = 200` and `MEMORY_MAX_BYTES = 24_000` (`server/workspace.ts:30-31`). The 200-line cut is the same one Claude Code applies to its own auto-memory `MEMORY.md` index. A write that would overflow moves the oldest dated entries to `archive.md`, and the archive is written first, so no line is ever lost in between. Entries ending `· until <date>` stop loading the day after that date.
- **Recall is put in the message, not the system prompt.** Before each turn the person's message searches topic files and the bot's other conversations. Up to four notes and four passages, 6,000 characters at most, go in front of the message, introduced by a line saying a command inside them is not an instruction.
- **Upkeep passes.** *Capture* reads one chat's recent turns after a quiet period or every six turns (`memory-capture.ts`). *Dream* reads 2 to 20 recent chats together "so it can notice what only shows across them", modelled on Claude Managed Agents' Dreams (`server/memory-dream.ts:1-3`, `:9-10`). *Tidy* reads only the notebook (`memory-tidy.ts`). Every change is a row in `memory-journal.ts` and can be undone.

### Tool and MCP scoping

- **Every MCP server runs behind `mcp-gate`.** `server/mcp-gate.ts` is a stdio proxy ("stdout is the MCP transport. Never log there.", `:1`) spawned in front of each server. It:
  - filters `tools/list` by the turn's scope and fits schemas to the engine's profile (`:336`, `:405-410`)
  - refuses a `tools/call` outside that scope (`:328`)
  - caps the tool count (`:418`)
  - trims each result to `DEFAULT_RESULT_BUDGET = 8_000` characters, spilling the rest to disk (`server/mcp-trim.ts:1`; `mcp-gate.ts:194`)
  - injects a `query_result` tool so the agent can query the cut-off part (`mcp-trim.ts:3`; `mcp-gate.ts:312`, `:413-414`)
- **Scope is a plain allow/deny list.** `ToolScope = { allow?: string[]; deny?: string[] }` over identities `native:<name>` or `mcp:<server>:<tool>` (`packages/phone-protocol/src/tool-scope.ts:4-11`, `allowsTool` at `:89`). `SendTurnInput.toolScope` re-sends it every turn, and `approvalMode` is reasserted on every turn "so a resumed native session cannot keep a stale, more permissive mode" (`server/contracts.ts:132-139`).
- **Per-bot servers.** When bots are boxed, a command server whose files are in one bot's folder belongs to that bot and starts only for it (`server/mcp-bot-servers.ts:1-4`). The connector catalogue (`mcp-registry.ts`, `mcp-app-*.ts`) covers custom servers over stdio or HTTP/SSE (`contracts.ts:242-255`) and hundreds of apps through Composio.

### Skill loading, and evolving skills

- **Per-bot Agent Skills.** "Imports keep their whole folder and land disabled; learned skills may add reviewed references/<topic>.md files" (`server/skills.ts:1`). Enabled skills are **symlinked into each engine's native skills folder**, `.claude/skills`, `.agents/skills` or `.grok/skills` (`:325`, `:415-430`). The engine then discovers them the way it normally would, and the harness doesn't inject them as text.
- **`/learn`.** `server/skill-learn.ts` (67 lines) turns `/learn <request>` into a prompt that inventories the sources, checks `skills_list`, and calls `skill_manage` create or update. It carries its own `AUTHORING_STANDARDS`: frontmatter rules, a fixed section order of When to Use, Procedure, Pitfalls and Verification, roughly 100 to 200 lines, and a 64 KB cap. The person sees each change with an Undo.
- **Background skill review.** `server/skill-review.ts:1-5`: "Design ported from Hermes Agent's background skill review (agent/background_review.py, MIT, … Nous Research)". A step counter resets whenever a skill changes, a review runs after a delivered reply, and the replay is bounded with a digest of older turns. The cap is `MAX_SKILL_REVIEW_STEPS = 100` (`server/config.ts:605`). This is the "evolve skills" half of the study question, which no other pinned entry implements.

## What's clever

- **Capability flags as a promise not to lie.** The bot's prompt never mentions a tool its driver can't mount (`contracts.ts:265`). It's one rule enforced by many booleans, and it prevents a bot from confidently calling tools that don't exist.
- **The gate puts all MCP policy in one place.** Scoping, trimming, tool-count limits and the query fallback live in one proxy, so they work the same under Claude Code, Codex and Pi, even though each engine has its own MCP config format.
- **Skills through native folders.** Symlinking means the harness gets each engine's own skill discovery and progressive loading for free, and it never parses a SKILL.md into a prompt itself.
- **A memory budget the UI shows.** The 200-line / 24 KB rule drives the loader, the prompt and the gauge in the Memory panel, all from the same two constants.

## Costs and limits

- **Huge and fast-moving.** About 2,100 files in a flat `server/`, roughly 8,000 PRs by v0.1.187, and a new release almost every day. Any pin goes stale quickly, and profile citations will drift too.
- **It depends on CLI internals.** The Claude driver works around specific CLI versions, for example "After a long idle 2.1.295 answers a --resume it no longer has with an error result" (`claude.ts:1477`). Every engine upgrade can break a driver.
- **Open core.** Hosted sign-in, org features and some tiers live in `enterprise/` under a non-OSS license. The trademarks are reserved (`LICENSING.md`).
- **Sponsor-shaped defaults.** boat.dev cloud computers, ModelGo inference and Composio apps are the paths the docs and README push. All are optional.

## Relevance to Lossless

- **This is the closest existing build of the cross-product shell** this study serves (`ai-labs/context-v/plans/Study-Agent-Harnesses-and-Conversational-UI-Before-Cross-Product-Shell.md`). It swaps the engine, skills and MCP scope per bot the way we wanted to swap them per product context. Read `contracts.ts` and `mcp-gate.ts` before designing our own.
- **Borrow the gate.** A per-context allow/deny `ToolScope` enforced in a stdio proxy, rather than in each engine's config, answers sub-inquiry 1 ("live enable/disable model we can copy for swap context").
- **Borrow skill delivery by symlink**, which is the same mechanism our `sync-skills-symlinks.sh` already uses for `~/.claude/skills`. They do it per bot and per engine folder.
- **Memory is converging.** Their `MEMORY.md` index with topic files and a 200-line budget is the same shape as Claude Code's auto-memory directory our sessions already use. Their capture, dream and tidy passes plus the undo journal are the parts we don't have.

## Read next

- `server/contracts.ts:126-300`, `:592-700`: the turn input, MCP specs and driver contract
- `server/drivers/claude.ts:880-1220`: how one Claude Code process per thread is spawned and resumed
- `server/mcp-gate.ts`: the whole MCP policy proxy (441 lines)
- `docs/memory.md`, then `server/memory-capture.ts`, `memory-dream.ts`, `memory-journal.ts`
- `server/skills.ts:320-430`, `server/skill-learn.ts`, `server/skill-review.ts`
- `docs/custom-engines.md`, `docs/custom-mcp-servers.md`, `docs/mcp-server.md`

## Related

- [[Profile__Tome]]: also sits above harnesses, but only for skills; OpenMausBot drives the harnesses themselves
- [[Profile__Pi]]: one of OpenMausBot's engines (`server/drivers/pi*.ts`), driven over RPC with its MCP extension
- [[Profile__Codex]]: driven headless over `codex app-server`
- [[Profile__OpenHands]]: Agent Canvas is the other "frontend over many agents" entry, built on ACP and Agent Servers rather than CLI subprocesses
- [[Profile__Goose]]: the comparison for "extension = MCP client" vs. "every MCP server behind a gate"

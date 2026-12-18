# ANALYSIS — Agent AFK

> Static-only deep dive. Authorization: **static-only** (no install, no execution).
> Analyst workflow: `repo-deep-dive-analyst`. All structural claims cite file paths; all behavior claims are `[static]`.

## 1. Repos cloned

| Field | Value |
|---|---|
| URL | https://github.com/griffinwork40/agent-afk.git |
| Resolved via | `npm view agent-afk repository` (npm package `agent-afk@5.166.1`, author Griffin Long; homepage docs.agentafk.com) |
| Commit | `de74555e96129b50a46e991709638a34e7ae4aec` (shallow `--depth 1`) |
| License | Apache-2.0 core (`LICENSE`); open-core model — Pro/Team are separate commercial plugins, not in this repo (`LICENSING.md`) |
| Size on disk | ~35 MB (incl. `.git`); 2,036 files under `src/` |
| Stack | TypeScript ESM, Node ≥ 22, pnpm; test runner vitest (`package.json`, `vitest.config.ts`) |

## 2. Architecture map

Entry point: `src/cli/index.ts` (bin `afk` → `dist/cli.mjs`, `package.json`). Library export: `src/index.ts`.

```
agent-afk/
├── src/
│   ├── cli/                  (237 files) CLI surfaces: chat, interactive REPL, daemon,
│   │   ├── commands/         one-shot `chat`, `interactive.ts`, `daemon.ts`, `doctor.ts`,
│   │   │                     `bg.ts` (background jobs), `farm.ts` (speculative worktree
│   │   │                     branches), `improve`, `insights`, `migrate` (imports Claude Code
│   │   │                     /Codex config), `marketplace.ts`, `plugin.ts`
│   │   ├── commands/interactive/  REPL: terminal-state parser, verdict cards, afk-push
│   │   ├── slash/            slash-command dispatch (`/afk`, `/review`, plugin skills…)
│   │   ├── config/           config types + loader; **DEFAULT_CLI_PERMISSION_MODE here**
│   │   └── input/, render/, _lib/   TTY input, terminal compositor, shared UI helpers
│   ├── agent/                (146 files) the harness core
│   │   ├── session/          agent-session, closure-guidance, subagent output capture
│   │   ├── providers/        anthropic-direct/, openai-compatible/, xai/, shared/
│   │   ├── tools/            tool handlers (bash, file ops, web), schemas.ts,
│   │   │   ├── hooks/        path-approval-hook, bash-restriction-hook
│   │   │   └── handlers/     write-denylist.ts, read-denylist-carveout.ts
│   │   ├── subagent/         fork resolution/types; dag.ts, dag-subagent.ts (compose DAG)
│   │   ├── trace/            witness layer: writer.ts, emit.ts, events.ts, receipt.ts
│   │   ├── daemon/           headless scheduler + `gates.ts` (sessionstart cooldown)
│   │   ├── hooks.ts + default-hook-registry.ts   PreToolUse hook framework
│   │   ├── afk-mode-gate.ts  **the AFK irreversibility gate (see §3/§5)**
│   │   ├── risk-classifier.ts  safe/medium/high taxonomy (single source of truth)
│   │   ├── permission-policy.ts  pathContainmentBypassed() predicate
│   │   ├── elicitation-router.ts module-scope approve/deny router (no deadline by design)
│   │   ├── afk-channel.ts + afk-ledger-channel.ts  HMAC-signed ledger remote-control
│   │   ├── routing-directive.ts  END_OF_TURN_DIRECTIVE (terminal states) + skill routing
│   │   └── awareness/presence.ts  session presence files (blockedSince markers)
│   ├── telegram/             (90 files) Telegraf bot
│   │   ├── bot.ts            update routing, allowlist middleware (fail-closed)
│   │   ├── session-manager.ts  per-chat/topic sessions sharing the CLI session store
│   │   ├── streaming.*.ts    live output streaming to chat (sender, watchdog, progress)
│   │   ├── elicitation-handler.ts / elicitation-telegram.ts  phone-side approve/deny UI
│   │   └── handlers/         /afk, /sessions, /usage, /cwd, message + photo/document
│   ├── bundled-plugins/awa-bundled/skills/  shipped skills: shadow-verify/, review/,
│   │                         false-completion-gate/, devils-advocate/, ground-claim/…
│   ├── skills/               skill executors incl. mint/ (spec→build→ship pipeline)
│   ├── config/               env registry, settable-keys.ts (human/agent config tiers)
│   ├── improve/, insights/   self-improvement scanner + telemetry aggregators
│   ├── web/                  fetch + egress-guard; web-server/ local web UI
│   └── paths.ts              **entire ~/.afk/ and <cwd>/.afk/ layout, documented**
├── prompts/                  prompt markdown (system prompt etc.)
├── docs/                     philosophy/afk-contract.md ("witness" contract), specs/,
│                             decisions/, audits/, proposals/
├── scripts/                  postinstall.mjs + many self-audit scripts (see §5)
├── tests/, src/**/*.test.ts  colocated vitest suites (very high test-file density)
└── website/                  docs/agentafk.com Next.js site
```

## 3. Core flows

### 3.1 AFK-mode high-risk approval round-trip `[static]`
`PreToolUse` hook → `createAfkModeGate` (`src/agent/afk-mode-gate.ts:139`) → `classifyRisk(toolName, input, {cwd, workspaceRoot})` (`src/agent/risk-classifier.ts`) returns `safe|medium|high`. Only `'high'` is gated; `medium`/`safe` run unattended (deliberate: "autonomous work has to be useful", afk-mode-gate.ts:31-33). For a high-risk op in the main session, the gate builds an approve/deny form elicitation (`buildApprovalRequest`, afk-mode-gate.ts:396) and races `elicitationRouter.route()` against a **deny-on-timeout** (default 300 000 ms, armed only via `onActive` once the prompt is actually shown, afk-mode-gate.ts:175-196). Timeout, deny, cancel, decline, or unrecognised choice → `block`. Every exit path emits a `hook_decision` audit event via `emitHookDecision` (`src/agent/trace/emit.ts`). Subagents (`parentSessionId` set) never prompt — hard block (afk-mode-gate.ts:367). No operator reachable → router declines immediately → block (`src/agent/elicitation-router.ts`). `send_telegram` is always exempt (afk-mode-gate.ts:295). An in-workspace `rm -rf <generated-dir>` carve-out (`src/agent/afk-mode-rm-allowlist.ts`) downgrades routine clean-rebuild deletes; it fails closed on anything unrecognized.

### 3.2 Phone supervision via HMAC-signed session ledger `[static]`
In AFK mode the REPL swaps its stdin elicitation handler for the ledger channel (`src/agent/afk-ledger-channel.ts`): the agent's question is appended as an `elicitation` record to `~/.afk/state/sessions/<id>/events.jsonl` (`getSessionLedgerPath`, `src/paths.ts:763`); the Telegram daemon tails the ledger, renders the prompt to the operator's phone, and writes back an `elicitation_response` (or `abort_request`) **signed with a per-session HMAC key** stored at `~/.afk/state/sessions/<id>/session.key`, written 0600 (`src/paths.ts:767-777`). The REPL-side channel acts only on verified records; unsigned/forged replies are ignored (afk-ledger-channel.ts header invariants #4/#5). The stdin keyboard handler always races alongside, so the phone path is additive and the only cross-process hop is the ledger file — no socket, no poller. Telegram side: `src/telegram/bot.ts` (Telegraf), `createAllowlistMiddleware` rejects all updates when the allowlist is empty (fail-closed), `src/telegram/elicitation-telegram.ts` renders inline keyboards.

### 3.3 Terminal-state protocol (Done / Blocked / Asking / Interrupted) `[static]`
`END_OF_TURN_DIRECTIVE` (`src/agent/routing-directive.ts:98-124`) is appended in code to the system prompt on interactive surfaces only (REPL, Telegram), so it survives user-supplied prompt tiers and never corrupts programmatically-consumed output (one-shot chat, subagents). The model must end every turn with one of four headings, each with a fixed bullet schema (Done requires a durable Evidence pointer — "never transcript-only"; Blocked names the unblock condition; Asking carries one precise question; Interrupted names where state was saved). The parser `parseTerminalState()` in `src/cli/commands/interactive/terminal-state.ts` walks the last ~40 lines of the final assistant text and drives the verdict-card UI. Companion skills harden it: `false-completion-gate` (`src/bundled-plugins/awa-bundled/skills/false-completion-gate/SKILL.md`) can only downgrade a false Done to Blocked ("the asymmetry is safe by construction"), and the routing directive makes `ask_question` a last resort with "proceed on stated assumption" as the default (routing-directive.ts:56-78).

### 3.4 /shadow-verify adversarial verification pipeline `[static]`
Packaged as a bundled skill (`src/bundled-plugins/awa-bundled/skills/shadow-verify/SKILL.md`) plus a runtime nudge (`src/agent/shadow-verify-nudge.ts`). Flow: (1) pre-flight normalizes sub-agent claims to `[CLAIM_ID] subject :: predicate :: evidence_ref`; unanchorable claims are `UNVERIFIABLE` immediately; >50 claims halts for operator scoping. (2) Dispatch 2–3 parallel shadow sub-agents — one per claim — which receive the claim + the search surface but **not** the original reasoning or verdict ("withhold the conclusion, not the map"); default verifier type is tool-locked to read-only tools; each dispatch carries an explicit `max_tool_use_iterations` budget. (3) Verdicts `CONFIRMED / REFUTED / STALE / UNVERIFIABLE` merge into a gate verdict `PASS / WARN / FAIL`; FAIL blocks downstream use. Composition-axis guard: an artifact-internal CONFIRMED requires ≥1 upstream-caller + ≥1 downstream-consumer read; ≥2 verifiers citing the same artifact triggers `UNVERIFIED-ECHO-CHAMBER`. Loop capped at 3 rounds, then escalate to user. Budget-exhausted verifiers (`tool_use_loop_capped`) are downgraded to UNVERIFIABLE — "never merge a capped CONFIRMED".

## 4. Run evidence

**Not run: static-only.** Per authorization, nothing was installed or executed (`npm install`, `afk`, and tests were not run). All flows above are traced from source. Test suites exist (`vitest.config.ts`, colocated `*.test.ts`, `tests/pty/`) but were not executed.

## 5. Risks & notable findings

- **Permission posture — prior anomaly CONFIRMED in code.** `DEFAULT_CLI_PERMISSION_MODE: PermissionMode = 'bypassPermissions'` (`src/cli/config/types.ts:433`); `loadConfig()` defaults to `bypassPermissions` when `afk.config.json` sets nothing (verified by `src/cli/config.test.ts:1447-1477`). Meaning: **new installs start with typed-file path containment and the path-approval prompt OFF** (`src/agent/permission-policy.ts:27-38`). The UI mitigates by surfacing a `⚡ bypass` status chip (`src/cli/status-line.ts:36,545`; palette note at `src/cli/palette.ts:100` says the badge is deliberately informative, not alarming, "bypass is the default CLI mode now"). Setting `permissionMode: 'default'` re-enables containment + prompts (`src/config/settable-keys.ts:276`).
- **Privilege-escalation guard:** `permissionMode` is a **human-tier** config key — the agent cannot flip itself to `bypassPermissions` via config tools (`src/config/settable-keys.ts:241,276`; enforced in `src/config/mutate.test.ts:151`).
- **AFK (`autonomous`) mode ≠ bypass:** path containment is also bypassed in AFK (so unattended runs don't stall on keyboard prompts), but the afk-mode-gate becomes the sole path-containment layer — workspace-escape writes classify `high` and require approval (afk-mode-gate.ts:60-67). Subagent cwd is caller-supplied and only format-validated, so the gate anchors the containment boundary to a trusted root, never the child cwd (afk-mode-gate.ts:310-329, `trustedChildRoot`).
- **Fail-closed write denylist:** `BUILTIN_WRITE_DENYLIST` (`src/agent/tools/handlers/write-denylist.ts:34-`) covers `~/.ssh`, `~/.aws`, `~/.gnupg`, `/etc`, AFK's own config/state tree, `~/.npmrc`, Docker credentials, LaunchAgents/systemd dirs; symlink-resolved prefix matching; built-ins are intentionally non-removable via env. Bash risk table additionally gates outbound HTTP write verbs (`-X POST/PUT/PATCH/DELETE`, `curl -d`, …) as high-risk (`src/agent/risk-classifier.ts` BASH_HIGH).
- **Self-audit tooling:** `package.json` ships `audit:sdk`, `audit:env` (env-access registry), `audit:filesize`, `audit:funcsize`, `audit:module-state`, `fix:pins` (hash pinning) scripts — unusually heavy internal hygiene.
- **Install-time execution:** `postinstall` (`scripts/postinstall.mjs`) only checks whether npm's bin dir is on PATH, prints a hint, and always exits 0 — benign. No curl-pipe-sh instructions found; install is `npm install -g agent-afk`.
- **License:** Apache-2.0 core with NOTICE; open-core — Pro/Team skill packs are separate commercial plugins (`LICENSING.md`). No Commons Clause; commercial embedding allowed.
- **Prior-research anomalies not verifiable from code:** npm download counts vs. GitHub stars and conflicting price sheets live in npm registry / `website/` marketing content, not in the runtime; not re-verified here. The one security-relevant anomaly (bypass-by-default) is real and confirmed above.
- **Notable scale:** version 5.166.1 with 2,036 src files and 237-file CLI — a very large, fast-moving single-author codebase; docs/specs/decisions directories suggest spec-driven development, likely agent-assisted.

## 6. Confidence & gaps

- **High confidence:** permission defaults, gate taxonomy, approval round-trip, terminal-state protocol, ~/.afk layout, Telegram bridge mechanics — all read directly from source with tests corroborating.
- **Not run:** nothing executed; runtime behavior (e.g. actual prompt rendering, ledger tail latency) inferred from code + tests only.
- **Not fully traced:** provider loop internals (`src/agent/providers/anthropic-direct/loop/`), the `/mint` pipeline phases, daemon scheduler trigger types beyond sessionstart cooldown, web-server UI, iMessage bridge (referenced in elicitation-router comments but not located).
- **Marketing/website claims** (price sheets, download counts) out of scope of the code and not verified.

## 7. Borrow-worthy for CommandDeck

1. **Three-tier risk taxonomy as a single source of truth** — one pure function `classifyRisk(toolName, input, ctx)` → `safe|medium|high` consumed identically by the gate, the status line, and the audit log (`src/agent/risk-classifier.ts`, consumed in `src/agent/afk-mode-gate.ts:330`). CommandDeck's "small vs large blast radius" gate should be one shared classifier, not per-surface logic.
2. **Approve/deny round-trip with deny-on-timeout armed on display** — the timeout starts only when the prompt actually leaves the queue and is shown (`onActive` arming, `src/agent/afk-mode-gate.ts:175-196`), so queue wait is never charged against the operator's window. Every exit path funnels through one `decide()` that emits a structured `hook_decision` audit event — exactly the auditable decision log CommandDeck wants.
3. **Human-tier vs agent-tier config keys** — the agent is mechanically barred from escalating its own permission mode (`src/config/settable-keys.ts:241,276`). Directly applicable to CommandDeck launch gating.
4. **File-as-channel remote control with per-session HMAC** — supervision needs no server: an append-only JSONL ledger + `session.key` (0600) gives signed approve/deny/abort across processes (`src/agent/afk-ledger-channel.ts`, `src/agent/afk-channel.ts`, `src/paths.ts:752-777`). Cheap, auditable, and the keyboard path always races alongside so remote control is additive, never a liveness dependency.
5. **Terminal-state contract injected in code, parsed mechanically** — a fixed Done/Blocked/Asking/Interrupted schema appended to the system prompt in code (not a user-editable prompt file) and parsed from the turn tail (`src/agent/routing-directive.ts:98-124`, `src/cli/commands/interactive/terminal-state.ts`). Gives CommandDeck machine-readable squad status without structured-output APIs.
6. **/shadow-verify claim protocol** — normalize claims to `subject :: predicate :: evidence_ref`, withhold the conclusion from verifiers, explicit per-verifier budgets, verdict taxonomy (CONFIRMED/REFUTED/STALE/UNVERIFIABLE + echo-chamber guard), 3-round cap then escalate (`src/bundled-plugins/awa-bundled/skills/shadow-verify/SKILL.md`). A ready-made adversarial review gate for CommandDeck's pre-launch checks.
7. **Fail-closed defaults with carve-outs that also fail closed** — write denylist non-removable via env (`src/agent/tools/handlers/write-denylist.ts`), empty Telegram allowlist rejects everyone (`src/telegram/allowlist.ts`), rm-allowlist downgrades only confidently-classified cases (`src/agent/afk-mode-rm-allowlist.ts`).
8. **Witness-layer path discipline** — one module (`src/paths.ts`) owns the entire state tree with per-entity ID charset validation before any `join()` (`assertSafeJobId`, `isSafeLedgerSessionId`), blocking path traversal at every accessor by construction.

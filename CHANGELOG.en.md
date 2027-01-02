English | [中文版](CHANGELOG.md)

# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); newest first.
The Codex edition is derived from
[DannyMac180/sol-advisor](https://github.com/DannyMac180/sol-advisor); entries marked
`fork` describe changes relative to that upstream.

---

## 2027-01-02 — Codex auxiliary roles use current models

The three Codex auxiliary roles now pin GPT-6 Luna / max, GPT-6.1 Terra / high and GPT-6.2 Sol / high. OpenAI retired GPT-5.6 Sol and Terra on 2026-12-23. These are the same tiers at lower credit prices, with reasoning effort unchanged. All three were called with the desktop Codex CLI on 2027-01-02; the standalone 0.150.0 CLI is too old and returns `model_not_found` for every current model.

The installer now upgrades role files that match the 1.1.2 templates byte for byte, after saving a backup. Files the user edited are still refused. The Codex plugin is now 1.1.3.

## 2026-12-23 — Codex model advisory hook could not start on Windows

`hooks.json` used `$PLUGIN_ROOT`, which neither cmd nor PowerShell expands, so every prompt showed `UserPromptSubmit Failed`. It now uses `${PLUGIN_ROOT}`, which Codex expands itself, plus `commandWindows` (using `python`). A regression test starts the registered command in a real shell. The Codex plugin is now 1.1.2; the hook must be trusted again after updating.

## 2026-12-21 — Claude cross-CLI workers: relax Antigravity `agy -p`

Per the maintainer's 2026-12-21 decision (Antigravity terms section 6 allows calling the CLI "as a tool or subagent from another harness" and "headless mode"), the Claude `cross-cli.md` policy note is rewritten: agents such as Claude Code, Codex and Hermes may call the unmodified official `agy -p` (including agent-relay `--run agy`), and it is listed as a third invocation method. Still prohibited: passing the OAuth token to third-party software, wrapping it as a raw model proxy (opencodex `google-antigravity`, antigravity-manager / 8045, Hermes `custom:agy`), modifying or bypassing the runtime, sharing the subscription among people, and evading detection. The ROADMAP row "restore cross-CLI hand-off to Gemini", which waited on the old policy, is removed. The older 2026-10-30 entry is left unchanged.

## 2026-11-22 — Codex GPT-6.2 and weekly allowance routing

The Codex primary default is now `gpt-6.2-sol/medium`, with `gpt-6.2-astra/low` for exceptional complex work. The inspector and hook support both new pairs while retaining legacy compatibility; the Codex plugin is version 1.1.1. Within 24 hours of a weekly allowance reset, authorized pending work may use a stronger eligible auxiliary and necessary verification within its selected risk route to aim to use the remaining subscription allowance. Do not dispatch or repeat work just to consume allowance.

## 2026-11-17 — Claude cost policy: native advisor call cost

The Claude `cost-policy.md` adds one rule: each Claude Code native advisor call re-reads the whole conversation, is not cached, is billed at the advisor model rate, and has no setting to cap call count (checked against the official docs on 2026-11-17). Do not turn the advisor on mid-way through a long conversation; dispatch a subagent or summarize to a file first. Claude edition only; other platforms have no such native feature.

## 2026-10-30 — Claude cross-CLI workers: redirect Antigravity to Desktop App

Aligned the Claude cross-CLI documentation and orchestration skill with the maintainer's 2026-10-27 policy: removed recommendations to invoke `agy` via agy-staff or `agent_relay send --run agy` (`agy -p` headless CLI execution against the personal subscription), added a policy note, and documented the permitted path of dispatching tasks to Antigravity Desktop App via agent-relay (`python -m agent_relay send --to antigravity --subject <title> --kind task --project <repo> --ref antigravity-session:new`), opening a new conversation in Desktop's sidebar under its own login. Desktop dispatch has no `--timeout` (the primary session bounds its wait), runs directly in the configured repository (confirm a clean working tree before dispatch), and sidecar only prompts the worker to reply with `--kind result` without auto-replying.

## 2026-10-29 — Upstream check input fixes

`check_upstream_updates.py` now reads NUL-delimited filenames with Git `-z`, preserving complete paths containing spaces and Chinese characters. Baseline loading validates the JSON object, required strings, and non-negative integer watermarks; type errors name the field and return exit code 2 instead of a traceback. Added offline `unittest` regression coverage.

## 2026-10-25 — route-guard supports Antigravity

The same `claude/templates/route-guard.py` now guards Antigravity: register it in `hooks.json` with `--agent antigravity`, and every allow answers `{"decision": "ask"}`. Antigravity's PreToolUse payload carries only `toolCall` and `conversationId`, so the hook reads `~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl` to see whether the current turn declared a route. Two safety valves: while the transcript does not yet show the guarded call, it allows; and it denies at most once per conversation turn, so a lagging transcript cannot loop. `brain/` and `knowledge/` are exempt. An example group is in `antigravity/templates/hooks-example.json`.

Verified on real use (2026-10-24 12:00 to 10-25 03:00 +08:00, 10 conversations with edits, 20 turns): 5 denials, 0 turns denied twice, and all 5 declared a route and edited successfully in the same turn; 13 turns declared up front; 2 turns neither declared nor were denied, both short follow-ups to a declared turn (allowed by design). 63 tests.

## 2026-10-24 — Claude route-guard: fewer false blocks

Two false-block patterns found in 30 days of real use (7,221 edits, 291 denials) are now allowed:
- **Auto memory is exempt**: writes under `~/.claude/projects/*/memory/` no longer need a route (64 denials). Memory upkeep is never delegated, so a declaration only cost a round trip.
- **Continuation turns pass**: if a route was declared in the previous 3 turns and the new user message is at most 40 characters ("continue", "Try again", "yes"), the turn counts as the same task. 69 of 126 denied turns were like this. Long messages or older declarations still need a fresh route.
- Background-task notifications no longer count as turn boundaries (already in the local hook since 2026-09-19; the template had missed it).

Known trade-off: a very short new instruction ("switch tasks") rides on the previous declaration. 27 tests; the new cases fail against the old hook.

## 2026-10-23 — Antigravity hook docs: PreToolUse must return a decision

Docs only. Antigravity requires `decision` in a `PreToolUse` answer; an empty `{}` is read as a deny (`tool call denied by pre-tool hook: `) and blocks every guarded command. This happened in harness-guard and was fixed by allowing with `{"decision": "ask"}`. The trap is now documented in `antigravity/README.md`, `antigravity/templates/README.md` and `antigravity/docs/WORKFLOW.zh-TW.md`.

## 2026-10-10 — Cost contracts and Hermes

Default Codex primary is GPT-6.1 Sol/medium. The four plugins are 1.1.0; a native Hermes edition joins them. Preserve role pairs and routes, trim worker briefs, reuse traceable unchanged-state checks when permitted, and record honest cost evidence. Claude native and 3P profiles have separate capability checks; advisor calls and parallel workers remain optional.


## 2026-10-02 (Cursor and Antigravity aligned to the model standard)

### Changed

- **Cursor delegation now has three implementer lanes.** `advisor-sonnet-implementer`
  becomes the default delegate lane (`claude-sonnet-5-5-medium`: well-specified
  implementation, docs, slides, spreadsheets). The new `advisor-sonnet-deep-implementer`
  (`claude-sonnet-5-5-high`: debugging with an unclear root cause, changes across many
  files, high-risk or wide-blast-radius work) takes over the role the Sonnet implementer had
  before. `advisor-composer-implementer` (`composer-2.5`, unchanged) narrows to mechanical
  batches only. `advisor-opus-reviewer` moves to `claude-opus-5-5-high` (was
  `claude-opus-5-thinking-high`); its role and `readonly: true` are unchanged. The
  escalation ladder is Composer, then Sonnet implementer, then Sonnet deep implementer,
  after which the primary decides and never silently switches model. The model IDs were
  re-checked with `cursor-agent models` on 2026-10-02. Cursor plugin version is now 1.0.2
  and the verifiers match.
- **Antigravity keeps two implementer lanes.** The subagent `model` field documents only
  the tiers `inherit`, `flash`, and `pro`, and there is no per-subagent effort field
  (effort lives in model-ID suffixes and the CLI `--effort` flag), so no agent and no field
  is added; the same standard is expressed by tier instead. `advisor-flash-implementer`
  becomes the default delegate lane (well-specified implementation and mechanical batches)
  and `advisor-pro-implementer` is the deep lane. The escalation ladder is Flash, then Pro
  implementer, after which the primary decides. The reviewer is unchanged. `plugin.json`
  has never carried a version field, so there is no version to bump.
- The four routes, one auxiliary by default, preflight, throttling, pinned-ID fail-closed,
  and reviewer rules are unchanged. Claude Code and Codex are unchanged.

## 2026-09-29 (Claude Code model standard: Opus / Sonnet / Haiku split)

### Changed

- **Claude Code delegation now has three implementer lanes.** `advisor-sonnet-implementer`
  becomes the default delegate lane (`sonnet` / `effort: medium`: well-specified
  implementation, docs, slides, spreadsheets). The new `advisor-sonnet-deep-implementer`
  (`sonnet` / `effort: high`: debugging with an unclear root cause, changes across many
  files, high-risk or wide-blast-radius work) takes over the role the Sonnet implementer had
  before. `advisor-haiku-implementer` narrows to mechanical batches only (renames, formatting,
  grep summaries, applying an already-proven template). The escalation ladder is Haiku,
  then Sonnet implementer, then Sonnet deep implementer, after which the primary decides and
  never silently switches model family. The four routes, one auxiliary by default, preflight,
  throttling, and reviewer rules are unchanged.
- **The settings example is now Opus 5.5 / medium with a subagent default model.** `model`
  is `claude-opus-5-5`, `effortLevel` is `medium`, and `env.CLAUDE_CODE_SUBAGENT_MODEL`
  (`claude-sonnet-5-5`) is new; it only affects subagents that name no model, while plugin
  agents keep their own `model`. A subagent without an `effort` field inherits the primary
  session's effort, and Claude Code has no global subagent-effort setting.
- **Claude plugin version 1.0.2.** Documentation, the activation guide, templates, and both
  verifiers (agent inventory, model map, effort checks) now match. Codex, Cursor, and
  Antigravity are unchanged.

## 2026-09-27 (Sol default after hands-on evaluation)

### Changed

- **The default Codex primary is now `gpt-6-sol/medium` (`fork`).** Hands-on use found
  Luna / Medium insufficient, so Sol / Medium is now the everyday default. Luna / Medium
  remains available for lower-cost work, while Astra / Low remains reserved for exceptional
  complex work. The three supported pairs and all auxiliary roles are unchanged.
- **Codex plugin version 1.0.3.** Documentation, standing-attestation examples, and
  verifiers now match the new default. Claude Code, Cursor, Antigravity, and other
  runtimes are unchanged.

## 2026-09-27 (Plus-aware primary default)

### Changed

- **A three-tier Codex primary policy (`fork`).** The default is now
  `gpt-6-luna/medium`, with `gpt-6-sol/medium` for harder everyday work and
  `gpt-6-astra/low` for exceptional complex work. Each is an exact pair whose
  model and effort cannot be mixed; auxiliary implementers and reviewers are unchanged.
  The standing-attestation inspectors, advisory hook, documentation, and tests now
  enforce the same policy.
- **Codex plugin version 1.0.2.** Other runtimes remain unchanged and keep their
  existing versions.

## 2026-09-21 (provider-lane throttling recovery)

### Changed

- **A machine-verifiable 429 recovery contract across all four runtimes (`fork`).**
  Codex, Claude Code, Cursor, and Antigravity now treat provider `429 / Too Many
  Requests` as temporary unavailability of the selected model lane, not as a code
  failure or changed risk classification. The contract preserves checkpoints and
  ownership, permits at most one confirmation retry after a bounded backoff, stops
  immediate retry loops and duplicate workers, forbids silent model substitution,
  and resumes the same role, specification, ownership, and verification plan. A
  low-frequency scheduled retry is used only when persistent work was requested and
  the runtime supports it.
- **Plugin version 1.0.1.** Codex, Claude Code, and Cursor manifests now publish the
  patch version, and both PowerShell and POSIX verifiers pin the throttling contract
  and version. Antigravity's manifest schema has no version field, so only its bundle
  content and verifier changed.

## 2026-09-11 (route guard false blocks)

### Fixed

- **`route-guard.py` blocked edits that had already been declared.** Claude Code does not always write the assistant's text blocks to the transcript: one long session held 818 assistant records, only 45 with text, while every tool call's arguments were written. Reading prose alone turned a real declaration into a missing one and blocked Edit/Write repeatedly. Tool-call `description` fields now count too; they need the full `SELECTIVE ROUTE: solo|delegate|audit|full` form (a full-width colon is accepted), so a command that merely searches for the phrase does not. The refusal text now says how to recover from a false block, and `claude-md-snippet.md` now asks for the declaration in that turn's first tool-call `description` as well. Five new tests, confirmed to fail against a mutant with the new branch removed.

## 2026-08-23 (upstream PR #26 and CodeQL coverage)

### Added

- **`tools/check_links.py` and a gate for it (`fork`).** This repo is mostly documentation
  that points at itself: four editions, each with a README, docs, a plugin skill and
  reference files, all cross-linking to the root and to each other -- 49 Markdown files
  and 90 relative links. Renaming or moving a file breaks those links **silently**:
  nothing errors, the link just stops resolving, and the next reader gets a 404 instead
  of the contract they were sent to read. The check covers relative links only (external
  URLs stay a human's job, so this remains offline and deterministic) and takes its file
  list from `git ls-files`, so a local scratch file can never turn the gate red. Measured
  now: 49 files, 0 broken; injecting one broken link was confirmed to fail it. Wired into
  both `dev_check.ps1` and CI.
- **An advisory primary-model hook (`fork`, taken from upstream PR #26 and rewritten).**
  The primary's model is the one field this plugin can only take on attestation:
  `inspect-agent-runtime` reads an auxiliary's rollout, but the primary's own model and
  effort are generally unobservable from inside the session, so the gate can only label
  the result operator-attested. If the host hands the active model to a hook, that
  **one field** stops being attested and starts being observed.
  `hooks/observe_primary_model.py` does exactly that much: one advisory line when the
  prompt invokes `$agent-advisor-codex:orchestration`, silence otherwise.
  Upstream's version is shell plus `jq`. This fork is Windows-first and a default
  Windows host has no `jq` (verified here: `jq: command not found`), while `python3` is
  already a dependency of `verify.sh` -- so it is rewritten in Python: same behaviour,
  on a dependency this repo already carries.
  `tests/test_observe_primary_model.py` (13 cases) pins three properties: it **never
  blocks** (every unexpected input path exits 0 with no output, so a host that does not
  supply `model` costs nothing and the gate is unchanged), it **never claims reasoning
  effort** (hooks see the model, not the effort; implying otherwise would weaken the
  gate it exists to strengthen), and it **never authorizes orchestration**. The model
  string passes a conservative charset check before it reaches developer context --
  it is somebody else's string. Both `verify.sh` and `verify.ps1` now require the files.

### Changed

- **CodeQL now also scans `python` (`fork`).** It scanned only `actions`, on the stated
  grounds that this repo had no application code to scan. Four editions later that
  premise is gone: `antigravity/scripts/fix_hook_quoting.py` **rewrites the user's own
  hooks.json**, `claude/templates/session-start-activation.py` sits in the user's
  session-start path, and `codex/tools/check_upstream_updates.py` handles external API
  responses. All three take somebody else's data and touch somebody else's files, which
  is the shape worth scanning. Shell and PowerShell remain outside CodeQL's support and
  stay covered by the verify scripts and tests.

### Upstream

- **PR #26 judged in four parts**, one adopted (details in `docs/UPSTREAM.md`): the
  root-rollout `--primary` inspection does not apply (this fork's inspector serves
  auxiliaries only; the primary goes through attestation); reading only the latest turn
  context is **deliberately not adopted** -- a declared route must hold for the whole
  delegated run, so a mid-thread model change is contradictory evidence and taking the
  latest entry would let the contradiction pass silently (the condition that would
  change this is recorded in `docs/UPSTREAM.md`); the `configure-model-hook` skill is
  not adopted; the advisory hook is. `reviewed_pr_through` moves to 26.

## 2026-08-23 (development environment)

### Added

- **`tests/`, using stdlib `unittest` with no external dependency.** The previous change
  shipped `fix_hook_quoting.py` without tests, which was a real gap. Ten tests pin the
  contract a repair tool for a session-blocking config has to hold: a dry run writes
  nothing, `--apply` backs up first, a second run is idempotent, invalid JSON is refused
  rather than rewritten, non-Python commands are left alone, and the shipped
  `hooks-example.json` is itself already correct. Mutation-tested to confirm the tests
  actually catch regressions: removing the backup step fails 2 of them, and letting the
  dry run write fails 1.
- **Bilingual README and CHANGELOG**, matching the convention used across the other
  repositories: `README.md`/`CHANGELOG.md` in Chinese, `README.en.md`/`CHANGELOG.en.md` in
  English, cross-linked in both directions.
- **`NOTICE.md`**, separating fork attribution and license notes from the README, and
  recording which editions descend from upstream and which are new work here.

### Changed

- `tools/dev_check.ps1` and CI both run the unit tests. When python is absent locally the
  gate prints an explicit SKIP naming CI as the authority for tests, rather than passing
  silently.

## 2026-08-23 (hook quoting)

### Added

- **The Antigravity hook quoting trap, reproduced and documented.** Antigravity splits a
  hook command into argv itself instead of handing it to a shell, so a quoted script path
  keeps its quote characters inside the filename and the interpreter fails with
  `[Errno 22] Invalid argument`. Reproduced directly: passing a filename that literally
  contains quotes yields exactly that error, while the bare path runs. Claude Code passes
  hook commands to a shell, where the quoted form is correct — this is the one line that
  must not be copied between the two editions.
- **Why it is worse than an ordinary config bug.** `PreToolUse` hooks run before the tool
  does, so a broken hook fails every guarded tool call — including the ones an agent would
  use to repair the file. The observed failure mode is an agent stuck asking a human to
  fix the config by hand.
- **[`antigravity/templates/hooks-example.json`](antigravity/templates/hooks-example.json).**
  Correctly shaped blocks with the reasoning inline, including the note that with no shell
  to strip quotes there is no way to express a path containing spaces.
- **[`antigravity/scripts/fix_hook_quoting.py`](antigravity/scripts/fix_hook_quoting.py).**
  Repairs an already-broken `hooks.json`: dry run by default, backs up before writing,
  and re-parses the result. It parses JSON rather than regex-editing raw text — every path
  in that file is dense with escaped backslashes, and a pattern that misses leaves the
  hook config unparseable, which is harder to diagnose than the `Errno 22` it was meant to
  fix.

### Changed

- Both Antigravity verifiers gained a fifth gate asserting the hook example stays
  unquoted, `python`-invoked, space-free, and placeholder-only, and that the repair script
  keeps its dry-run default and its backup step.
- `claude/templates/settings-example.json` now says explicitly that its quoted form is
  correct *for Claude Code* and must not be copied into Antigravity.

## 2026-08-23 (Cursor and Antigravity editions)

### Added

- **Cursor edition (`agent-advisor-cursor`).** A Cursor-native plugin bundling the
  orchestration skill, three subagents, and an always-apply rule. Cursor subagent
  frontmatter carries `model`, `readonly`, and `is_background` but no tool allowlist, so
  reviewer isolation uses `readonly: true` — which Cursor enforces at runtime, unlike the
  Claude Code edition's prompt-level contract. Cursor has no stable family aliases, so
  each lane pins a model ID from `cursor-agent models` and fails closed when that model
  is unavailable.
- **Antigravity edition (`agent-advisor-antigravity`).** An Antigravity-native plugin
  bundle: skill, three subagents, and an always-active rule. The subagent `model` field
  takes a tier (`inherit`, `flash`, `pro`) rather than a dated ID, so lanes survive model
  releases. Validated with Antigravity's own checker: `agy plugin validate` reports 1
  skill and 3 agents processed.
- **Activation ships inside the plugin for both new editions.** Installing the plugin is
  enough to make route declaration standing behaviour — no user-level context file is
  edited, unlike the Claude Code edition. The Antigravity edition also ships an
  `AGENTS.md`/`GEMINI.md` snippet as a fallback.
- **One observed installer detail, documented so nobody re-derives it.** `agy plugin
  install` prints a component summary listing skills, agents, commands, MCP servers, and
  hooks — never rules — and `agy plugin list` reports `components: ["skills","agents"]`.
  The installer nevertheless copies the whole bundle, `rules/` included, into
  `~/.gemini/config/plugins/<name>/`, which is itself a global customization root, so the
  rule is discovered from there.

### Changed

- `tools/dev_check.ps1` and `.github/workflows/ci.yml` run the two new verifier pairs;
  the POSIX job now covers four editions.
- Root `README.md` gained both editions in the edition table, install sections, and the
  repository layout. `AGENTS.md` and `CLAUDE.md` record that each edition must express
  lane isolation with what its own runtime enforces, and must never ship a frontmatter
  field whose accepted values that runtime does not document.

### Notes

- The Antigravity reviewer deliberately ships no `tools` allowlist. The field exists in
  the schema, but the tool-name vocabulary it expects is not part of the published
  customization documentation, and a guessed identifier would silently widen or empty the
  lane's permissions. Both verifiers assert the field stays absent.

## 2026-08-23 (Claude Code persistent activation)

### Added

- **Persistent activation for the Claude Code edition.** Installing the plugin only puts
  the skill on the shelf — `orchestration` is invoked on demand like any other skill, so
  route declaration never became the default behaviour of a session. New guide
  [`claude/docs/ACTIVATION.zh-TW.md`](claude/docs/ACTIVATION.zh-TW.md) documents the
  method that makes it standing behaviour, verified on native Windows 11.
- **Copy-paste templates under [`claude/templates/`](claude/templates/README.md).** A
  `CLAUDE.md` snippet (the primary method — that file is loaded into every session, so no
  hook is required), a `settings.json` example pinning the Opus family plus `effortLevel`,
  and an optional `SessionStart` hook that injects the directive through a channel that
  survives context compaction. The hook is Python, not shell: a hook command starting with
  a bare `bash` resolves to WSL on Windows, where the home directory differs and the script
  silently never runs.
- **Manual installation path for non-TUI entrypoints.** `/plugin` is an interactive
  terminal panel and cannot open in the desktop app, VS Code, web, or SDK sessions. The
  guide records the JSON registration `/plugin install` performs — `known_marketplaces.json`
  and `installed_plugins.json` — including the hidden `.claude-plugin/` directory that must
  be copied for Claude Code to recognise the plugin at all.
- **Three documented traps that make a correct setup look broken.** A running session
  writes its own `effortLevel` back over an external edit; a launcher `--model` flag
  silently overrides `settings.json`; and `CLAUDE_CODE_EFFORT_LEVEL` locks effort for the
  whole session so the user cannot change it.
- **Session-scope table.** A change reaches new sessions and `claude --continue`/`--resume`
  sessions, but never a process that is already running: CLAUDE.md, `settings.json`, hooks,
  and the plugin list are all snapshotted at startup.

### Changed

- `claude/scripts/verify.sh` and `claude/scripts/verify.ps1` gained a fourth gate covering
  the activation assets: the files exist, the settings example stays on the Opus family with
  a supported `effortLevel`, the hook command invokes Python rather than a bare `bash`, the
  snippet keeps its four route names and its skip-without-error fallback, and no template
  leaks a real home directory instead of the `<you>` placeholder.
- Root `README.md`, `claude/README.md`, and `claude/docs/WORKFLOW.zh-TW.md` link the new
  guide; `CLAUDE.md` records the constraint that `claude/templates/` is copied into someone
  else's home directory and must stay generic.

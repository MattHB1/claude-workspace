# Changelog

All notable changes to the claude-workspace plugin are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.26.1] - 2026-11-25

### Fixed
- **Headless PR draft switch.** `headless-env.sh` now prints `PR_DRAFT=0` or `PR_DRAFT=1` (default `1` when `WORKSPACE_PR_DRAFT` is unset). Headless mode reads that line instead of the environment, so `WORKSPACE_PR_DRAFT=0` opens a ready PR.

## [1.26.0] - 2026-11-13

### Added
- **Headless mode.** An unattended runner can take one tracker ticket to a pull request. It turns headless on with `WORKSPACE_HEADLESS=1` and gives the ticket in `WORKSPACE_TICKET`. No step waits for a person. Each run ends as `pr_opened`, `blocked` or `failed`, and writes `run-summary.json`. The runner guide is `docs/headless.md`. The CI checks are `check-headless.sh`, `check-run-summary.py` and `check-headless-run.sh`.

### Changed
- The docs say that the prompts and reminders in the interactive workflow apply to interactive mode only, and link `docs/headless.md`.

## [1.25.0] - 2026-11-13

### Added
- **`judge` agent.** A read-only agent (model `claude-sonnet-5-5`, effort medium) that rules on a question before it reaches you. It decides anything that the ticket, proposal, tasks or code can answer. It returns DECIDED or ASK_USER for each question. It escalates only irreversible or destructive actions, security or secrets, money or external communication, unwritten product intent, and scope change beyond the ticket.

### Changed
- The agent count is nine in the README files, manifests and docs. The `judge` agent is in each agent table and read-only list.

## [1.24.0] - 2026-11-13

### Changed
- **Search bounds.** `research-harvester` INV-R1 greps the symbols this change touches and their direct callers, records anything unmapped as a risk, and stops. The implementer and the Necessity checks in `task-checker` and `implementation-verifier` do one search for the thing being added, then decide. A bound is a note, then the work continues. It is not a question.
- **Safe checkpoint** means after a task passes verification. Session end still runs teardown. Escalation is two cases: a fact that is not in the repo and not in the ticket, or one extra check when the change touches authentication, data loss, or a public API.
- **Each rule once.** The session-age `/clear` nudge is one block. Check limits are Hard Rule 5. The four guards are one table. One sole-writer table. `context-snapshot.md` is retired in one sentence.
- **Orchestrator skill split.** `SKILL.md` is the always-loaded core. `session-and-git.md` and `memory-maintenance.md` load only when a section says so. The cross-project file is `<base>/MEMORY-XPROJECT.md`, from the harness base directory.

### Removed
- Moved out of the always-loaded skill, into docs: metric recipes, the cost and prompt-cache notes, the INV13 git-ignore note, the old `**ACTIVE**` history, and the conform-hook explanation.

### Fixed
- `ideation-spiral` skill description is quoted YAML, so the structural skill check can read it. The words are unchanged.

## [1.23.0] - 2026-11-13

### Changed
- **Adversary effort** — `task-checker` and `implementation-verifier` now set `effort: medium`.
  Their models stay `claude-opus-5-5`. The Split-AC union check stays on the verifier. It is a
  bounded read of the sibling tasks' outputs against the whole acceptance criterion, so it does
  not keep the whole agent on `high`.
- **Decide, do not ask** — for work git can undo, the orchestrator decides and reports. The
  "ask if unsure" lines are gone, and a handoff is a one-line status that states the next move
  (for example "proposal updated → planning tasks"). Push, open-PR, worktree removal, and tracker
  write-back still ask `y/n`. The same handoff wording in `docs/workflow.md` and
  `docs/why-it-refuses.md` matches.
- **`task-checker`** — it FAILs only a finding it has verified and can cite. A gap it can point
  at in the proposal still FAILs. An unclear or unverifiable concern is WEAK / INFORMATIONAL,
  not a FAIL and not BLOCKING.

### Removed
- **Task-risk `tier`** — the journal schema no longer records `tier: T1|T2|T3`, and Metric 1
  (tier assigned per task) is gone. The flow already has no complexity-tiering. Metrics 2–5 keep
  their numbers. `docs/memory.md` drops the field too. An old journal entry that still holds
  `tier` stays valid. Do not write `tier` on a new entry.

## [1.22.0] - 2026-11-04

### Added
- **Merge check** — at Bootstrap and at Switch, the workspace skill lists the linked worktrees of
  the repo. For each one, it asks `gh` if the branch's pull request has merged. When the PR has merged, it
  asks `remove worktree <path>? y/n`. On "y" it runs `git worktree remove`. On any other answer it
  does nothing.
- The check skips a worktree when the path is this session's checkout, when another session
  marker uses the path, when the worktree has uncommitted or untracked files, or when the worktree
  is detached. It also skips silently when `gh` fails (no `gh`, no login, no remote, no PR).
- The prompt first lists the git-ignored files that the removal deletes. Git-ignored files do not
  stop the prompt. When there are any, one line says the worktree has them. Then the prompt shows
  the first 10 entries, one per line, and `and <N> more` when there are more than 10. The prompt
  line comes last. When there are none, only the prompt line shows.
- The check never uses `--force`. It does not delete the branch. It writes nothing to the tracker.

## [1.21.0] - 2026-10-23

### Added
- **One initiative per session** — each session picks its own initiative at start from a list of
  open initiatives plus "new initiative". The pick lives in the session marker
  `~/.claude/.workspace-active/<session_id>` as `root=`, `checkout=` and `slug=` lines.
- **Live-session lock** — a second session cannot pick an initiative that another live session
  uses. A repo with `.workspace/main-commits` that holds `allowed` allows one live session only.
- **Worktrees** — in a repo without `.workspace/main-commits` set to `allowed` (main-locked), a second session on the same checkout gets a git worktree
  under `.claude/worktrees/<slug>` on the initiative's own branch. Existing worktrees are reused.
- **`.github/ci/check-multi-live.sh`** — checks the per-session picks and the worktrees.

### Changed
- New initiative branches start from a fetched `origin/<default>` with `--no-track`. The
  first push sets the upstream.
- Hooks find one shared `.workspace/` at the main checkout from any worktree
  (`autolog.get_project_root`). `SessionEnd` deletes the session marker. Step 0 writes the marker
  with `statusline-marker.py --session/--cwd`.
- `conform-registry` makes no change when the registry has no `**ACTIVE**` row.
- The status line and `autolog.py` take the initiative only from the session marker. They no
  longer read the registry.
- Docs describe the new flow.

### Removed
- The registry `**ACTIVE**` marker. The plugin does not write it. An old row with the marker still
  loads, but it sets no initiative for any session.

## [1.20.0] - 2026-10-20

### Changed
- **Questions before the proposal** — the orchestrator now asks the questions that need the user
  after research and before `proposal-writer` runs. It formats them with the `ask` skill and sends
  the answers to `proposal-writer`. A question that comes up only while the proposal is written
  waits until after the proposal check and before task planning.
- **`research-harvester`** — marks each open question "for the user" (product direction or scope)
  or "for the proposal" (a safe default exists).
- **`proposal-writer`** — records each user answer in the proposal with its date. After a late
  answer, it changes only the lines that the answer affects and lists each changed line or AC id.
- **`task-checker`** — one proposal check cycle has at most three checks: the first check plus two
  fix-and-recheck rounds. After a user answer, it checks only the changed lines. After a third
  FAIL, the orchestrator stops and talks with the user about the approach. The build check does
  not change: one fix, one re-check.
- Docs (`concepts.md`, `workflow.md`) and the root `README.md` describe the new flow.

## [1.19.0] - 2026-10-14

### Added
- **`code-quality` skill** — checks code, or a proposal's acceptance criteria against the live code,
  against the project's rules. The rules come from the "Code quality" section of the root
  `CLAUDE.md`. When the project has no such section, the skill uses two fallback rules: single
  source of truth, and DRY (do not repeat yourself) for data and code. It gives file:line evidence.
  It reports only and changes no file. It gives its findings to the user. The user starts it with
  `/claude-workspace:code-quality`, or the checking agents read it.
- **Fix check in `research-harvester` (INV-R2)** — for a ticket, the agent now checks, before the
  proposal, the problem, the cause, and whether the ticket's fix acts at the cause. Facts that the
  code does not show become questions for the user. The orchestrator saves the ticket text as
  `research/ticket.md`. Research is a required step for a ticket.
- **Quality check in the checking agents** — the orchestrator passes the path of the skill. An
  agent that cannot read the skill reports "quality check not run" and does not give PASS.
- The new skill is in the CI lists and in the skills table of the plugin README.

### Changed
- **`proposal-writer`** — a ticket proposal now has a "Ticket:" line and a "Fix check" line. The
  agent puts findings in "Needs you" with three choices: build as asked, change this ticket, or
  raise a new ticket. Planning waits while a finding is "awaiting user".
- **`task-checker`** — new INV-C3 (fix-check gate) and INV-C4 (quality check). A code-quality rule
  is a stated standard, not a design preference.
- **`implementation-verifier`** — it now runs a quality check on the changed lines. A "spec
  requires break" finding goes to the user. The implementer does not get it.
- **`write-issue`** — when Claude raises a need itself, it checks the need against the live code
  before it writes the issue.
- **Docs** — the docs now describe `task-checker` as a check of the proposal before planning. The
  flow diagram shows the check before the plan.

## [1.18.0] - 2026-10-09

### Changed
- **Decide, do not ask** — the orchestrator now does work that git can undo without a question, and
  reports what it did. It still asks before work that git cannot undo, such as push, open-PR and
  tracker write-back. The user still sets product direction. The registry-consolidation check and
  the index-bloat check no longer ask "y/n". They run, then report one line. The orchestrator logs a
  problem that does not relate to the work in hand, and asks the user to raise a new ticket or add
  it to this ticket. The proposal-writer now splits its decisions into "Decided by default
  (undoable)" and "Needs you". The question batch holds only the "Needs you" items.

## [1.17.0] - 2026-10-09

### Added
- **`ask` skill** — formats questions for the user. It starts when the user must answer a question
  or make a choice. Outside the workspace it is best effort, because Claude chooses when to start it.
- **`write-issue` skill** — writes issues for a tracker. It asks for a "y" before it writes. It
  assigns each new issue to the person who uses the skill, unless the user names another assignee.
- **`plain` skill** — rewrites the last output in plain words. The user starts it with
  `/claude-workspace:plain`. Claude does not start it by itself.
- **Question batch rule** — the orchestrator now collects all questions for the user, including the
  proposal-writer's "Decisions needed", into one batch. It asks the batch after research and the
  proposal, and before task planning. It formats the batch with the `ask` skill.
- The three new skills are in the README skills tables and in the CI frontmatter check
  (`.github/ci/check-skills.sh`).

### Changed
- **Plain-voice rule** — the orchestrator now speaks to the user in plain words: short sentences,
  common words, and each term explained before use. The README files and `docs/concepts.md`
  describe this rule.
- The README badges now show 1.17.0. They showed 1.16.2 while `plugin.json` showed 1.16.3.

### Removed
- **`PERSONA.md`** — the orchestrator persona of 1.15.0 is gone, with its Bootstrap read. The plain-voice
  rule replaces it.

## [1.16.3] - 2026-09-29

### Changed
- **Sonnet agents pinned to Sonnet 5.5** — the three Sonnet agents (`implementer`,
  `research-harvester`, `context-recovery`) now use `claude-sonnet-5-5` in place of the `sonnet`
  alias. A pinned agent fails when the user has no access to that model; it does not fall back. The
  README files and `docs/install.md` name the new ID.

## [1.16.2] - 2026-09-25

### Removed
- **`felt` self-rating** — the orchestrator no longer asks for a `waiting`/`rework`/`steering`
  rating when an initiative closes. The `felt` journal field is gone from `SKILL.md`,
  `docs/memory.md`, and `benchmark/reference-task.md`. Old journal entries that hold `felt` stay
  valid. The deterministic signals (verifier `outcome:`, Metric 4b, edit-churn, the Repeated-FAIL
  guard) are unchanged.

## [1.16.1] - 2026-09-25

### Changed
- **Opus pin lifted to Opus 5.5** — the four pinned Opus agents (`proposal-writer`, `task-planner`,
  `task-checker`, `implementation-verifier`) now use `claude-opus-5-5` in place of `claude-opus-4-8`.
  The README files and `docs/install.md` name the new ID.

## [1.15.0] - 2026-08-12

### Added
- **Orchestrator persona** — a `PERSONA.md` conversational persona for the orchestrator (calm,
  formal, precise "internal architect" voice), loaded via a mandatory Bootstrap read. Workspace-only
  and voice-only: it changes how the orchestrator talks, not what it does or decides.

## [1.14.0] - 2026-08-04

### Added
- **Telemetry v1** — a lean, per-initiative "improvement signal" for directional reassurance and
  regression-catching (explicitly not a causal go/no-go gate). Almost entirely reuse of existing
  machinery; no new agent, env var, hook, or run-log file:
  - **`felt:` operator self-rating** — an optional-but-recorded journal frontmatter block
    (`waiting`/`rework`/`steering`, each 1–5, plus a free-text line), recorded once per initiative at
    final teardown, wired into the mandatory teardown flow so it is not skipped.
  - **Mandatory verifier `outcome:`** — `outcome: pass|fail|retry` is now required on every
    `implementation-verifier`/`task-checker` journal entry (previously conditional), making the
    rework signal usable.
  - **Metric 4b — steering effort** — a verifier-scoped, fail-only variant of the efficiency-metric
    recipes; mid-task user-correction logging is explicitly out of scope for v1.
  - **Repeated-FAIL guardrail** — a deterministic `grep`/`wc` advisory guard under the Consolidation
    policy, fired at the existing Bootstrap/Teardown trigger points (no new firing mechanism).
  - **Artefact-classed edit events** — the autolog hook now tags each `edit` event with an additive
    `artefact_class` field (deterministic path classification), so code-file churn is separable from
    the ~94% planning/journaling noise. Strictly additive: the seven existing event fields are
    unchanged.
  - **`benchmark/reference-task.md`** — one fixed, re-runnable reference task (pinned to a named
    baseline commit/tag) to sense same-task deltas across pipeline versions, reusing the per-initiative
    `journal.md`/`events.jsonl` as its run-home.

### Changed
- `.gitignore` now excludes Python bytecode (`__pycache__/`, `*.pyc`).

### Notes
- Per-task token/cost and per-dispatch `duration_ms` remain deliberately out of scope; INV12 (per-task
  wall-clock/tokens not derivable) is unchanged. Deferred pending evidence the felt signal is
  insufficient.

## [1.13.0] - 2026-08-04

### Added
- Agent-intrinsic invariants across the pipeline — task-agnostic "Always / Never" properties
  encoded directly in each role's prompt body and frontmatter `description` (and the orchestrator
  SKILL.md), so three recurring self-inflicted build-cost multipliers become structurally
  unavailable at each role's own decision point rather than living as passive advice:
  - **Completeness before commitment** — `research-harvester` INV-R1 (a brief must enumerate the
    complete footprint with coverage + named gaps); `proposal-writer` INV-P1 (scope closed over the
    known footprint); `task-checker` INV-C1 (open scope is a blocking FAIL).
  - **Structure follows the write-target** — `task-planner` INV-T1 (decompose by write-target;
    parallel waves derive from disjoint write-sets, never AC count); orchestrator INV-O3
    (dispatch bounded by disjoint write-targets).
  - **Verified before foundation** — `implementer` INV-I1 (returns work UNVERIFIED; self-proof is
    evidence, not sign-off) + INV-I2 (write-scope confinement); `implementation-verifier` INV-V1
    (verdicts from reality) + INV-V2 (split-AC union closure, pinned to the `Shares AC:` marker);
    `context-recovery` INV-CR1 (preserve verification status, never silently upgrade); orchestrator
    INV-O1 (never build atop/report-done unverified work) + INV-O2 (verification status travels with
    every reference, generalising the journal `trust:` field).
- No new pipeline stage, gate, hook, script, CI job, checklist, or agent was added — the canonical
  8-agent set is unchanged and `archivist` is untouched.

### Fixed
- README version badges corrected to track the released plugin version (were stale at 1.11.1).

## [1.12.0] - 2026-08-04

### Added
- Per-agent reasoning-effort levels: every one of the 8 subagents now pins an `effort:`
  in its frontmatter, set to the minimum its role needs — a drift-containment lever, since
  surplus effort gives an agent latitude to reason past its single-responsibility boundary.
  Write-capable generators are capped (implementer `low`; proposal-writer/task-planner
  `medium`); read-only adversaries get `high` (task-checker, implementation-verifier —
  no write tools, so more reasoning only deepens scrutiny); read-only reporters/movers stay
  `low` (context-recovery, archivist); the read-only generative synthesiser research-harvester
  is `medium`.

### Changed
- The 4 opus agents (proposal-writer, task-planner, task-checker, implementation-verifier)
  are pinned from the floating `opus` alias to the exact version `claude-opus-4-8`. The
  alias now floats to Opus 5, on which `high` effort enables deep extended thinking —
  undesirable for these roles and a second drift vector. Pinning to 4.8 keeps `high` in
  ordinary scrutiny mode. Invariant: the two adversaries must stay BOTH `claude-opus-4-8`
  AND `high` (reverting to the alias while keeping `high` would silently re-enable
  Opus-5 deep-thinking). The 4 non-opus agents keep their `sonnet`/`haiku` aliases.

## [1.11.1] - 2026-07-15

### Fixed
- Index-bloat and Epic/granularity guards now also fire on the `switch` and `create`
  initiative verbs, not only at bootstrap/teardown. Previously, switching into an
  already-bloated initiative mid-session ran neither size check until the next teardown or
  a fresh bootstrap. The switch verb now runs both checks (size-checks-only — it does not
  become a full bootstrap); the create verb references them for symmetry (neither can trip
  on a fresh, empty initiative). The Epic guard's definition is reconciled to name
  Switch/Create/Teardown as its firing points. Reuse-only: no new threshold, env var,
  file, agent, or inference signal.

## [1.11.0] - 2026-07-15

### Added
- Index-bloat guard: a deterministic byte-size trigger (`wc -c` against a provisional
  ~10-15 KB tunable threshold) on each initiative's `memory/index.md` — the file read in
  full every bootstrap. On crossing the threshold it surfaces a prompt-gated nudge to
  re-derive the index lean (pointers only); never automatic. Distinct from, and
  independent of, the registry consolidation threshold; because the index is overwritten
  rather than appended to, it re-derives rather than archives.
- Epic/granularity guard: a deterministic journal-entry-count signal
  (`grep -c '^timestamp:'` against a provisional ~30-entry tunable threshold) that
  surfaces an advisory teardown notice suggesting the initiative may be Epic-sized and
  worth splitting. Pure advisory: never blocks, never gates on `y`, never auto-splits.

## [1.10.0] - 2026-07-15

### Added
- Registry consolidation policy: a byte-size trigger (`wc -c` against a single tunable
  threshold), evaluated at bootstrap and teardown, gated by a one-line y/n prompt (never
  automatic); non-destructive procedure that relocates completed/superseded entries to
  `initiatives-archive.md` while trimming status cells and keeping live pointers in the
  main registry.

## [1.9.1] - 2026-07-06

### Added
- Split-AC closure check for cross-task verification.

## [1.9.0] - 2026-07-03

### Changed
- Collapsed the pipeline to a lean-by-default flow: retired the execution-tier rubric and
  the Lightweight Lane, removing multi-round correction/re-check loops from the default path.

## [1.8.1] - 2026-07-03

### Changed
- Lightweight Lane: dropped the file-count cap; L4 now serves as an anti-sprawl guard instead.

### Added
- Age-gated plan→implement `/clear` nudge.

## [1.8.0] - 2026-07-02

### Added
- Lightweight Lane: small, well-scoped changes can skip proposal/tasks and run
  implement → single adversarial verify with inline acceptance criteria.

### Changed
- Verification economy across all tiers: one check per stage, PASS is terminal, with a
  bounded delta-scoped re-check on FAIL.

## [1.7.0] - 2026-07-02

### Added
- SessionStart hook that auto-conforms a drifted `initiatives.md` registry to the
  canonical row format.

### Changed
- Active-initiative marker resolution anchored to a whole-cell match (statusline and
  logging resolvers).

## [1.6.6] - 2026-07-01

### Fixed
- Logging: `Read` now gets its own `event:"read"` discriminator instead of being
  mislabelled as an edit.

## [1.6.5] - 2026-07-01

### Added
- Age-gated `/clear` reminder on initiative create/switch.

### Fixed
- Plugin README version badge bumped to match (CI drift-gate).

## [1.6.4] - 2026-07-01

### Fixed
- Release gate: also exclude the local `.workspace` dev state from the PII scan (Gate A).

## [1.6.3] - 2026-07-01

### Fixed
- Release gate: exclude the local, git-ignored `.workspace` dev state from the
  build-machinery scan.

### Changed
- Local `.workspace` dev state is now git-ignored.

## [1.6.2] - 2026-07-01

### Added
- Statusline git-branch segment.
- Plugin-consume documentation.

## [1.6.1] - 2026-07-01

### Fixed
- Statusline marker is now also written on `/workspace` slash-command entry (previously
  only written via the PostToolUse(Skill) hook, missing that entry path).

## [1.6.0] - 2026-07-01

### Added
- Automatic, session-aware initiative statusline (supersedes the earlier opt-in statusline).

## [1.5.0] - 2026-06-30

### Added
- Per-initiative `events.jsonl` observability hook (PostToolUse + Stop), with event
  discriminators and agent_id/agent_type attribution.
- Hooks bundled with the plugin (`hooks.json` + `${CLAUDE_PLUGIN_ROOT}`), with dual
  registration.

## [1.4.0] - 2026-06-26

### Added
- "Necessity invariant": every artefact must be the smallest, simplest thing that fully
  satisfies the real need (bidirectional traceability + reuse-or-justify); applied to
  right-size the ideation-spiral skill.
- Static version badge in the plugin README + a CI drift-gate to keep it in sync.

### Changed
- Plugin tree synced with the ideation-spiral skill and the folded methodology skills.

## [1.3.0] - 2026-06-25

### Added
- `ideate`/`decide`/`plan`/`reflect` methodology skills folded into the plugin (shipped
  to every installer).
- New `ideation-spiral` skill: a Frame→Diverge→Challenge→Converge loop with an in-skill
  adversarial pass and an objective convergence gate, plus `docs/ideation-spiral.md`.
- Opt-in statusline showing the active initiative.
- GitHub Actions release smoke-test gate (Tier 1 structural checks; Tier 2 headless load).
- Tiered execution-tier routing section in the skill, plus execution-tier verification
  rubric docs.
- Explicit "exit the workspace" verb, with how-to-leave docs.

### Changed
- Benefit-led rewrite of both READMEs.

### Fixed
- Tier 2 CI startup failures (invalid job-level `if`/indentation).

## [1.2.0] - 2026-06-22

### Changed
- Token-optimised tooling: SKILL slimmed, the cross-project tier moved to an on-demand
  include, and agents made leaner — reducing token consumption without weakening
  verification.

## [1.1.0] - 2026-06-19

### Added
- Repo-root README (overview, install, usage), restructured into a `docs/` set with a
  slim README index.
- Per-agent model selection (cost-optimized) + docs.

### Changed
- README rewritten to lead with what the workspace actually does.

### Fixed
- Agents now require evidence before blocking on external-state facts.

## [1.0.0] - 2026-06-19

### Added
- Initial release of the claude-workspace plugin: an 8-agent + orchestrator-skill
  pipeline for spec-driven change control.

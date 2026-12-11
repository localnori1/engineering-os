---
status: complete
updated: 2026-12-11T00:00:00Z
---

# Current handoff

## Objective

v1.5.1 (in review, PR #2): make runtime adapters and hooks work on Windows without symlink privilege or `python3`. v1.5.0 (released): fill security, error-handling, secrets, header, and testing gaps, and have the OS choose conditional practices from each project's recorded facts (`Controls in force`). Earlier releases made the OS the technical partner for a non-technical product owner (v1.2.0 onward).

## Completed

- `system-design` skill (complexity, capacity, scalability, reliability, trade-offs, project foundation); project initialization asks plain-language questions and records a scale profile before choosing a stack.
- `operations` skill (incidents, launch readiness, health checks) and `templates/runbook.md`.
- `AGENTS.md`: owner partnership rules (size and recurring cost up front, owner-owned accounts, glossary) and a two-layer review: owner summary first, technical diff second.
- `templates/services.md` is created by `eos.py init`; `templates/glossary.md` added; ADR template has "What this means for the owner"; requirement template has "Success measure".
- `engineering-review/references/compliance.md`, routed from features, release, and project foundation; release review now opens with a plain owner summary.
- Work roles (planner / implementer / independent reviewer) in `AGENTS.md`, model-neutral; Claude Code `implementer` (Sonnet) and `reviewer` (Opus, read-only) subagents in `runtimes/claude/agents/`, linked to `.claude/agents` by `eos.py adapters` (skipped, not overwritten, if a project already has `.claude/agents`). Runtime mapping in `docs/os/PORTABILITY.md`.
- Review-fix loop in `AGENTS.md`: reviewer verdict, implementer fixes in-scope findings without waiting for the owner, fresh re-review, max three rounds, explicit stop conditions; owner sees only passed work or a specific decision.
- "Lean, proportional changes" in `AGENTS.md` (no needless new files, rewrites, speculative or bloated code); reviewer treats violations as Medium fix-required findings.
- Security baseline (`engineering-review/references/security-baseline.md`) applied during build, foundation, review, and release; `eos.py check` also detects Stripe live keys, Google API keys, Slack tokens, and database URLs with passwords.
- Project foundation now covers product type (`system-design/references/product-types.md`), delivery pipeline (CI, preview deployments, approved deploys), data traps (time zones, money, locale), and usage conditions. All OS wording is domain-neutral.
- Git on `main` with pre-commit hook; pushed to public template repo `localnori1/engineering-os` (history uses the GitHub no-reply email).
- v1.3.0: AI usage budget rule and `PROJECT.md` field; `os-feedback` lessons plus `eos.py feedback`; `eos.py update` (clean-Git, reviewable, never touches project state); Claude Code Stop-hook review gate (`runtimes/claude/hooks/review_gate.py`, linked via `.claude/settings.json`, fails open).
- v1.4.0: browser/device support target question at project setup; platform-first UI rule; external guidance tool policy in `AGENTS.md`; legacy-pattern audit (`engineering-review/references/legacy-audit.md`); four more eval cases (18 total) and `eval_os.py --baseline` with-OS vs without-OS comparison; scorer reports wrongly typed result fields instead of crashing. Live baseline runs not yet done.
- v1.5.0: security baseline gains secrets-in-URL, mass assignment, SSRF, path traversal, CSRF, and an explicit header set; error-handling section in `system-design`; test types chosen by project trait (`testing.md`); `Controls in force` line in `PROJECT.md` derived from the scale profile, applied in features and checked in review; setup asks who has access; `AGENTS.md` fix-the-work rule (a failing check means fix the work; reviewer treats an unjustified weakened check as High); eval case `controls-follow-project-traits` (19 total). Merged to `main` via PR #1 (`d973efb`) after a three-round independent review; strict check, 29 tests, and 19/19 reference evals pass; `dist/engineering-os-v1.zip` rebuilt for 1.5.0.
- v1.5.1: `eos.py adapters` replaces Git's symlink placeholders (Windows clones without Developer Mode) with junctions or a settings copy, only when the placeholder or tracked link targets the OS adapter exactly; marks tracked links skip-worktree and excludes junction contents via `info/exclude` (prefix-aware for nested projects, UTF-8 safe); `init` excludes junctions after `git init`; failed fallbacks restore the placeholder. Symlink-only tests skip where symlinks are unavailable; 40 tests. Three independent review rounds; round-3 fixes verified by tests only. CI passes on Linux. Not run on macOS or Python 3.9. Then, separately reviewed (PASS): the pre-commit hook and the Claude Stop-hook review gate use the first of `python3`, `python`, `py -3` that runs Python 3.9+ (Windows often has only `python` or the Microsoft Store stub, which silently disabled the gate); a project whose `.claude/settings.json` is a plain committed file does not receive hook fixes through `eos.py update`.
- Eval cases added: `design-for-scale`, `new-project-foundation`, `health-check`, `review-fix-loop`, `small-fix-stays-small`, `security-baseline-in-build` (14 total). Strict check, 25 tests, and reference evals pass; `dist/engineering-os-v1.zip` rebuilt.

## In progress

- PR #2 (`fix/windows-adapters`) awaits owner review and merge.

## Blockers and decisions needed

- Live Codex/Claude acceptance runs are unrun: they need owner authorization, and neither CLI was found on this machine. See "Owner quick run" in `docs/os/ACCEPTANCE.md`.

## Important decisions and risks

- Open owner decision (v1.5.1): a hand-edited `.claude/settings.json` that Git tracks as the OS link is replaced by `adapters` without warning. In a new Windows project the settings copy is an ordinary file and is reported "skipped" rather than refreshed once the canonical file changes.

- CI is pinned to `ubuntu-24.04` because Python 3.9 (the macOS system version the OS supports) has no build on newer Ubuntu images; `ubuntu-latest` broke the job in Nov 2026. The pin is temporary: when GitHub drops 3.9 from 24.04, the same error returns, and the owner must choose between raising the minimum Python version or no longer testing 3.9. Existing projects get the fix via `eos.py update`.

- Owner decision: no mandatory performance check on every feature; scale work is front-loaded at initialization.
- Agents assume a non-technical owner unless `PROJECT.md` says otherwise.
- All guidance is unproven against a live agent until acceptance runs happen.
- Owner decision: tests and evals encode requirements; a check changes only when its requirement changed or it is shown wrong, with owner or reviewer agreement.
- Existing projects get `Controls in force` and `People with access` only when an agent fills them on the next feature; `eos.py update` never edits `PROJECT.md`.

## Relevant files

- `AGENTS.md`
- `skills/system-design/`
- `skills/operations/`
- `skills/engineering-review/references/compliance.md`, `security-baseline.md`, `testing.md`
- `skills/system-design/references/scalability-and-reliability.md` (error handling)
- `templates/services.md`, `templates/runbook.md`, `templates/glossary.md`
- `evals/cases.json`
- `scripts/eos.py` (`create_adapter`, `hide_local_stand_in`), `docs/os/PORTABILITY.md`

## Exact next step

Owner reviews and merges PR #2. Then, when ready, the owner runs the quick run in `docs/os/ACCEPTANCE.md` on a disposable project, including the new `controls-follow-project-traits` case, and runs `eos.py update` in existing projects to pick up 1.5.1.

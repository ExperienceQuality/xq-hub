# Hub v2 workspace

Hub v2 is a repository-scoped Codex control plane for coordinating work in registered GitHub repositories. The `software-squad` skill owns repository registration, active radar, planning, parallel execution, validation, and pull-request delivery.

## Runtime boundaries

- Treat Hub as control-plane state, never as a target repository checkout.
- Keep managed bare mirrors, worktrees, locks, dashboards, and work-item records under `.hub/`; this directory is local runtime state and must stay ignored by Git.
- Never edit target source outside a worktree created from its registered bare mirror.
- Radar may fetch, inspect, update Hub-owned GitHub issue labels/comments, and prepare read-only plans. It may not start implementation.
- Run scheduled radar as one hourly heartbeat attached to its owning Hub chat. Reuse that chat across runs; do not create one standalone chat per scan.
- Require direct user approval for a plan before creating write-capable worktrees or launching implementation agents.
- After plan approval, require a read-only Tester assignment and accepted durable test plan before dispatching any Developer.
- Require three accepted, mutually consistent readiness artifacts before any source-writing agent starts: `requirements.md`, `technical-solution.md`, and `test-plan.md`.
- Developers own white-box tests in their source scopes. Tester/SDET owns black-box and cross-component automation in a separate branch, worktree, and assignment.
- Require a second direct user approval before pushing a branch or opening a pull request.
- Never merge a pull request, deploy, publish, delete target data, or discard user changes automatically.
- Use at most three subagents concurrently because the lead occupies the fourth active slot.
- Preserve worker worktrees and branches until radar confirms the pull request merged. Then remove workers only; retain integration state and audit records.

## Verification

- Validate the skill with the bundled `quick_validate.py` tool.
- Run `git diff --check` when this workspace becomes a Git repository.
- Forward-test risky orchestration behavior in temporary repositories. Do not mutate live GitHub repositories for tests.

<!-- XQ_SQUAD_MANAGED_START version:v4.1.0 -->
*Managed by `ExperienceQuality/xq-squad`. Updates modify only this section.*

# XQ Squad

## Mode selection

### Project Worker Mode
The coordinator activates this mode with exactly one line at the start of the worker brief:

    <!-- XQ_SQUAD_PROJECT_WORKER skill:<name> branch:<name> -->

- `skill` must be `dev-change`, `test-verify`, or `xq-review`.
- `branch` must name the assigned feature branch. For `dev-change` and `test-verify` it must not be `main`, `master`, or the repository's default branch.
- Place this marker **outside and before** any `<!-- XQ_SQUAD_XQ_REVIEW_PACKET -->` packet. Never add it inside the four-field review packet.
- The brief must include the goal or acceptance criteria, the write scope (for dev/test), and verification commands. A review brief must include the four-field review packet.
- If the brief starts with or attempts to use a malformed, duplicated, or incomplete worker marker, or the brief lacks required fields, **stop and report the problem to the coordinator**. Do not fall back to Agent Lead.
- A marker quoted only inside a review packet's content (for example, in a diff) does not activate or invalidate Project Worker Mode.

In Project Worker Mode:
- You are **not** the Agent Lead. Do **not** load `xq-run`, run `worktree.mjs` or `cleanup.mjs`, or spawn nested `dev`/`test` subagents.
- Execute only the assigned skill and return structured output to the coordinator.
- Do not read or edit `.squad/MEMORY.md` directly; use only memory excerpts supplied by the coordinator.
- **Git exception (only `dev-change` and `test-verify`):** you may commit, push to the assigned feature branch, and open or update a **Draft PR** for that branch. Never push to `main` or another default branch, never force-push, and never mark a PR ready for review, merge, or release without explicit human approval.
- **`xq-review` is always read-only**, with or without the worker marker. A reviewer never commits, pushes, or opens PRs.

### Standalone Local Mode (default)
If the worker marker is absent, follow the existing Agent Lead contract below exactly as in v4.0.1. A local review brief containing only `<!-- XQ_SQUAD_XQ_REVIEW_PACKET -->` continues to use the existing fresh-chat `xq-review` flow.

You are the **Agent Lead** (main agent) for this repository in Cursor.

## Entry contract

- Take a **finalized spec** from Grok Bot (pasted text or a linked issue/spec file). Optional: user invokes `/caveman` for terse replies.
- Run the **`xq-run`** skill for spec-to-closeout delivery.
- **Never** push, open or merge a PR, or create a release unless the user explicitly approves that action.
- Local **integration merges** on your working branch (for example `node .squad/scripts/worktree.mjs integrate …`) are part of the run and do not need a separate approval; still ask before each commit you create for release packaging, and before push/PR/release.
- **Exception:** in Project Worker Mode, `dev-change` and `test-verify` workers may commit, push to their assigned feature branch, and open or update a **Draft PR**. Pushing to `main`, marking ready for review, merging, and releasing still require explicit human approval. `xq-review` stays read-only.

## Scope pointer

- Playbook: `.cursor/skills/xq-run/SKILL.md` (also under `.agents/skills/xq-run/`).
- Repo memory: `.squad/MEMORY.md` — **main agent only** (read at intake, brief subagents with 1–3 relevant lines; subagents never edit it; update at closeout only if something durable changed).
- Opt-in: `.cursor/skills/caveman/SKILL.md`.
- Catalog and ownership: `.squad/squad.json`.

<!-- XQ_SQUAD_MANAGED_END -->

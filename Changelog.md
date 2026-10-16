# Changelog

Full changelog: [CHANGELOG.md](https://github.com/tonycodersg/cass-claude-code/blob/master/CHANGELOG.md)

---

## v0.9.1 — 2026-10-16
- `--god` mode: fully autonomous, zero human touch — SWE writes plan itself, implements, creates PR, pr-reviewer fixes P1s + posts comment, comments on original Jira/GitHub ticket
- `--architect` mode: SA reviews plan before any code is written, applies Architecture Notes, posts approved plan to ticket, then implements
- `--full` mode: `--architect` + fix-review loop (pr-reviewer → SWE fixes P1+P2 → re-review, max 3 cycles) → final review posted when clean
- `sa` agent: new `--plan-review` flag for autonomous plan review, outputs `PLAN_STATUS: approved/rework`
- `pr-reviewer` agent: new `--full-mode` flag for loop-friendly review, outputs `REVIEW_STATUS: clean/issues`

## v0.9.0 — 2026-10-14
- `/cass:dev-feat --god` — fully autonomous mode: SWE creates PR → pr-reviewer reviews + fixes P1s + posts GitHub comment automatically
- `pr-reviewer` agent: posts review as GitHub PR comment after review; `--auto-post` skips the prompt
- `/cass:review`: lists all PR comment threads with `✓ resolved` / `✗ unresolved` status; walks through unresolved threads one by one
- `/cass:init` fix: replaced "press Enter" prompts with proper option pickers — prevents empty branch name corruption
- Session ref in PRs now uses `git rev-parse --short HEAD` instead of the broken `CLAUDE_SESSION_ID`

## v0.8.5 — 2026-10-14
- `/cass:doctor` output format: `cass v{ver}  ✓ N passed  ⚠ N warnings  ✗ N failed` — version always on first line
- Marketplace cache fix documented in README and Troubleshooting wiki

## v0.8.3 — 2026-10-13
- `/cass:eject` command — removes all repo-local cass config, undoes `/cass:init`. Pass `--hard` to also remove `.claude/commands/` overrides

## v0.8.2 — 2026-10-13
- `/cass:init` now checks prerequisites upfront (gh, uvx, git identity) — fails fast with exact fix commands

## v0.8.1 — 2026-10-13
- `/cass:doctor` shows installed cass version in report header

## v0.8.0 — 2026-10-13
- Post-PR callback hook — `/cass:pr` runs `.cass/hooks/scripts/post-pr.sh` after every PR (Slack, webhooks, Jira)
- `/cass:customize hooks` scaffolds `post-pr.sh` stub

## v0.7.0 — 2026-10-13
- First hooks: `PreToolUse` blocks destructive git commands, `Stop` nudges commit on dirty tree, `UserPromptSubmit` injects workspace context
- `/cass:commit` command
- `/cass:customize` command
- `.cass/` per-repo customization layer
- PR template resolution order: `.cass/pr-template.md` → `.github/` → built-in fallback

## v0.6.0 — 2026-07-25
- `/cass:test` smoke test (13 checks)
- `/cass:plan` accepts plain text or doc file
- Mandatory Risks table and Technical Context in plans
- `cass.projects` multi-project config in settings

## v0.5.0 — 2026-07-09
- `/cass:plan` — PO workflow with SA + planner agents
- `/cass:dev-feat` — parallel worktree + SWE agent workflow
- `/cass:pr` — worktree-aware PR creation
- `/cass:review` — pr-reviewer agent
- `/cass:clean-wt` — worktree cleanup

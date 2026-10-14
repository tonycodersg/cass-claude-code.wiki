# Getting Started

## First time setup

After installing the plugin, run this in any project:

```
/cass:init my-app
```

This will:
1. Check prerequisites (`gh`, `uvx`, git identity) — fails fast if anything is missing
2. Ask for worktree folder path and main branch
3. Create `.cass/` with PR and commit templates
4. Save project config to `.claude/settings.local.json`
5. Wire up git commit template

Then verify:
```
/cass:doctor
```

---

## Full workflow

### PO side — plan a feature

```
/cass:plan "add user authentication with JWT"
```

The planner agent clarifies requirements, assesses risks, and saves a structured plan as a Jira ticket or MD file.

### Dev side — implement

```
/cass:dev-feat docs/user-auth_2026-10-14.md
```

Reads the plan, writes an implementation plan, creates a feature branch + worktree, spawns SWE agents.

If the plan has parallel workstreams, agents work simultaneously in separate worktrees:

```
my-repo-agent-works/
  ├── feat-user-auth/        ← main feature branch
  ├── feat-user-auth-api/    ← agent 1 → PR to feat-user-auth
  └── feat-user-auth-ui/     ← agent 2 → PR to feat-user-auth
```

### Commit

```
/cass:commit
```

Stages changes, generates a semantic commit message from the diff, confirms with you, commits with `Co-authored-by: Claude` footer.

### Create PR

```
/cass:pr
```

Detects base branch automatically. Fires `.cass/hooks/scripts/post-pr.sh` if configured (Slack notifications, webhooks, etc.).

### Review

```
/cass:review
```

Spawns the pr-reviewer agent — returns P1 (must fix), P2 (should fix), P3 (nice to have) findings.

### Clean up

```
/cass:clean-wt
```

Lists worktrees with last-modified dates. Pick which to remove.

---

## Commit .cass/ to version control

After `/cass:init`, commit the templates so your whole team gets them on clone:

```bash
git add .cass/ && git commit -m "chore: add cass templates"
```

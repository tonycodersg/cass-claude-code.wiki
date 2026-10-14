# Commands Reference

## Setup

### `/cass:init [project-name]`
Initialise a project. Checks prerequisites, creates `.cass/` templates, saves project config, wires git commit template.

```
/cass:init my-app
```

Safe to re-run — merges config, skips existing files.

---

### `/cass:doctor`
Health check. Verifies `gh`, `uvx`, git identity, MCP servers, project config. Shows installed cass version.

```
/cass:doctor
```

---

### `/cass:customize [commands|agents|hooks]`
Scaffold a `.cass/` override package for this repo. Creates folder structure for command overrides, agent overrides, repo-specific hooks, and a `post-pr.sh` callback stub.

```
/cass:customize          # prompts for what to scaffold
/cass:customize hooks    # scaffold hooks only
```

---

### `/cass:eject [--hard]`
Remove all cass config from this repo. Undoes `/cass:init`.

```
/cass:eject          # removes .cass/, settings, git template, .gitignore entries
/cass:eject --hard   # same + removes .claude/commands/ overrides
```

Global plugin untouched.

---

## PO Commands

### `/cass:plan [text or doc path]`
Accept a requirement as text or doc file. Spawns SA + planner agents to investigate risks and gaps, presents a structured plan, then saves as Jira ticket or MD file.

```
/cass:plan "add payment integration with Stripe"
/cass:plan docs/requirement.md
```

---

## Dev Commands

### `/cass:dev-feat [plan/ticket] [--god]`
Read a plan or ticket, write an implementation plan, set up feature branch + worktree, spawn SWE agents.

```
/cass:dev-feat docs/user-auth_2026-10-14.md
/cass:dev-feat PROJ-123
/cass:dev-feat #42
/cass:dev-feat --god docs/user-auth_2026-10-14.md
```

**`--god` mode** — fully autonomous after plan approval:
1. SWE agents implement and create PRs
2. `pr-reviewer` agent spawns automatically per PR
3. P1 issues are fixed automatically
4. Full review is posted as a GitHub PR comment
5. Final report lists all PRs with review status

---

### `/cass:commit [hint or ticket ref]`
Stage changes, generate a semantic commit message from the diff, confirm, commit with `Co-authored-by: Claude` footer.

```
/cass:commit
/cass:commit PROJ-123
```

---

### `/cass:pr [base branch override]`
Create a PR from the current branch. Auto-detects base branch. Fires `.cass/hooks/scripts/post-pr.sh` after creation.

```
/cass:pr
/cass:pr staging
```

---

### `/cass:review [PR number or branch]`
Spawns the pr-reviewer agent. Returns P1 / P2 / P3 findings, then lists all PR comment threads with their resolved/unresolved status.

```
/cass:review
/cass:review 42
/cass:review feat/user-auth
```

After the review findings, Step 5 fetches all GitHub review threads and shows:

```
#   File             Line  Author    Status        Preview
1   src/auth.ts      42    reviewer  ✗ unresolved  "Check null case here…"
2   src/utils.ts     18    reviewer  ✓ resolved    "Rename this variable…"

2 unresolved · 1 resolved
```

If there are unresolved threads, offers to walk through them one by one — fix / dismiss / skip.

---

### `/cass:clean-wt`
List worktrees by project with branch name and last-modified date. Pick which to remove.

```
/cass:clean-wt
```

---

### `/cass:test`
13-step smoke test in an isolated temp repo. Covers init, templates, worktree creation, commit format, PR template, session ID. Cleans up after itself.

```
/cass:test
```

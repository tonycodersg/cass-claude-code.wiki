# Commands Reference

## Setup

### `/cass:init [project-name]`
Wizard-style project setup. Checks prerequisites, then asks all setup questions in one go — each with a recommendation and description. Confirms the full config before touching anything, then executes silently.

```
/cass:init
/cass:init my-app
```

**Questions asked upfront:**

| # | Question | Recommended |
|---|---|---|
| 1 | Project name | repo folder name |
| 2 | Main branch | `staging` |
| 3 | Worktree path | `../<repo>-agent-works` |
| 4 | PR template | cass default |
| 5 | cass-bot GitHub App | set up |
| 6 | Playwright CI workflow | add |
| 7 | Post-PR hook | skip |

After answering, shows a confirmation summary — user confirms or starts over. Then runs everything silently and prints a final report.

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

### `/cass:dev-feat [plan/ticket] [--god|--architect|--full]`
Read a plan or ticket, write an implementation plan, set up feature branch + worktree, spawn SWE agents.

```
/cass:dev-feat docs/user-auth_2026-10-14.md
/cass:dev-feat PROJ-123
/cass:dev-feat #42 --god
/cass:dev-feat #42 --architect
/cass:dev-feat #42 --full
```

All three autonomous modes are zero human touch — no plan approval, no prompts. All post results back to the original ticket (Jira or GitHub).

| Flag | Plan by | SA reviews plan | Fix-review loop | Ticket comment |
|---|---|---|---|---|
| `--god` | SWE | — | — | ✓ |
| `--architect` | SWE | ✓ before code | — | ✓ |
| `--full` | SWE | ✓ before code | ✓ max 3x | ✓ |

**`--god`** — SWE writes plan → implements → PR → pr-reviewer fixes P1s + posts GitHub comment → comments on ticket.

**`--architect`** — SA reviews plan first, applies Architecture Notes, posts approved plan to ticket → then `--god` flow.

**`--full`** — `--architect` + after PR: pr-reviewer reviews → SWE fixes P1+P2 → re-review, up to 3 cycles. Final review posted when clean.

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

# Customising cass

cass is a **global plugin** — shared across all your projects. Each repo can override any part of it via the `.cass/` customization layer.

Run `/cass:customize` to scaffold the override package.

---

## Structure

```
.claude/commands/             ← command overrides (Claude Code loads here natively)
  cass:pr.md                  ← this repo's version of /cass:pr
.cass/                        ← committed to your repo
  agents/                     ← agent overrides
    swe.md
  hooks/                      ← repo-specific hooks
    hooks.json
    scripts/
      post-pr.sh              ← post-PR callback (Slack, webhooks, Jira)
  pr-template.md              ← PR body template
  commit-template.md          ← commit message template
```

---

## Override a command

```bash
cp ~/.claude/plugins/cass/commands/pr.md .claude/commands/cass:pr.md
# edit .claude/commands/cass:pr.md
```

Claude Code uses `.claude/commands/cass:pr.md` instead of the plugin version for this project.

---

## Override an agent

```bash
cp ~/.claude/plugins/cass/agents/swe.md .cass/agents/swe.md
# edit .cass/agents/swe.md
```

---

## PR template

Edit `.cass/pr-template.md` — used by `/cass:pr` and the SWE agent.

Template resolution order:
1. `.cass/pr-template.md` — repo-specific
2. `.github/cass-pull_request_template.md` — legacy location
3. Built-in fallback

---

## Post-PR callback hook

`/cass:pr` runs `.cass/hooks/scripts/post-pr.sh` after every PR is created — if the file exists.

Arguments passed:
- `$1` — PR URL
- `$2` — source branch
- `$3` — target branch

**Slack example:**
```bash
#!/usr/bin/env bash
curl -s -X POST "$SLACK_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d "{\"text\": \"PR ready for review: $1 ($2 → $3)\"}"
```

**Generic webhook:**
```bash
curl -s -X POST "$CASS_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d "{\"pr_url\":\"$1\",\"branch\":\"$2\",\"target\":\"$3\"}"
```

If the file doesn't exist, `/cass:pr` proceeds silently — no setup required.

Run `/cass:customize hooks` to scaffold the stub automatically.

---

## Repo-specific hooks

Edit `.cass/hooks/hooks.json` — these run alongside the global plugin hooks:

```json
{
  "hooks": [
    {
      "event": "Stop",
      "command": "bash .cass/hooks/scripts/my-hook.sh"
    }
  ]
}
```

---

## What to commit

| Path | Commit? |
|---|---|
| `.cass/pr-template.md` | Yes |
| `.cass/commit-template.md` | Yes |
| `.cass/agents/` | Yes |
| `.cass/hooks/` | Yes |
| `.claude/commands/` | Yes |
| `.cass/settings.local.json` | No — gitignored |

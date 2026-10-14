# Troubleshooting

## `/cass:eject` or other commands show "Unknown command"

The marketplace cache is on an old version. Reinstall fresh:

```
/plugin uninstall cass@cass-marketplace
/plugin install cass@cass-marketplace --global
/reload-plugins
```

Then fully restart Claude Code.

**Still seeing the old version after reinstall?** The marketplace cache can persist across reinstalls. Full reset:

1. Uninstall: `/plugin uninstall cass@cass-marketplace`
2. Close and fully reopen Claude Code
3. Reinstall: `/plugin install cass@cass-marketplace --global`
4. `/reload-plugins`

Verify with `/cass:doctor` — the version is shown on the first line of the output.

---

## `/cass:doctor` shows Serena MCP failed

Serena requires `uvx`. Check if it's installed:

```bash
uvx --version
```

If missing:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Then restart Claude Code — Serena launches at session start.

---

## `gh` not authenticated

```bash
gh auth login
```

Follow the prompts to authenticate with GitHub.

---

## `/cass:init` fails with prerequisites missing

Run `/cass:init` — it checks all prerequisites upfront and prints exact fix commands for anything missing.

Common fixes:

| Issue | Fix |
|---|---|
| git identity not set | `git config --global user.name "Name"` and `git config --global user.email "you@example.com"` |
| `gh` not installed | `brew install gh` |
| `gh` not authenticated | `gh auth login` |
| `uvx` not installed | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |

---

## `git pull` in `~/.claude/plugins/cass` doesn't update commands

You have both a git clone **and** a marketplace install. The marketplace cache takes precedence and gets stuck on the version it was installed at.

Fix — remove the marketplace entry so Claude Code loads from your clone:

```
/plugin uninstall cass@cass-marketplace
```

Then restart Claude Code. From now on it loads from `~/.claude/plugins/cass` directly and `git pull` works as expected.

**To avoid this:** pick one install method. Don't mix clone + marketplace. See [[Installation]].

---

## `/cass:pr` post-PR hook not firing

Check the script exists and is executable:

```bash
ls -la .cass/hooks/scripts/post-pr.sh
chmod +x .cass/hooks/scripts/post-pr.sh
```

Run `/cass:customize hooks` to scaffold it if missing.

---

## Worktree folder not found

Re-run `/cass:init` — it recreates the worktree base folder. Or create it manually:

```bash
mkdir -p <worktree-path>
```

The path is stored in `.claude/settings.local.json` under `cass.projects.<name>.worktreePath`.

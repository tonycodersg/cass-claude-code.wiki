# Installation

> **Pick one install method and stick with it.** Mixing clone + marketplace causes the marketplace cache to take precedence and get stuck on old versions.

---

## Prerequisites

Install these before running `/cass:init`:

| Tool | Required | Install |
|---|---|---|
| [Claude Code](https://claude.ai/code) | Yes | — |
| [GitHub CLI (`gh`)](https://cli.github.com) | Yes | `brew install gh && gh auth login` |
| [uv / uvx](https://astral.sh/uv) | Yes | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Atlassian MCP | Optional | For Jira integration in `/cass:plan` |

`/cass:init` checks all of these upfront and fails fast with exact fix commands if anything is missing.

---

## Method A — Clone (recommended)

Reliable, always up-to-date with `git pull`. No cache issues.

```bash
# Latest stable (v0.8.3)
git clone --branch v0.8.3 https://tonycodersg@github.com/tonycodersg/cass-claude-code ~/.claude/plugins/cass

# Or track latest
git clone https://tonycodersg@github.com/tonycodersg/cass-claude-code ~/.claude/plugins/cass
```

Loads automatically in every Claude Code session. No restart needed.

**Update:**
```bash
cd ~/.claude/plugins/cass && git pull
```

---

## Method B — Marketplace

Easier to install, but the cache can get stuck on old versions.

```
/plugin marketplace add tonycodersg/cass-claude-code
/plugin install cass@cass-marketplace --global
/reload-plugins
```

**Update:**
```
/plugin update cass@cass-marketplace
/reload-plugins
```

**If stuck on an old version** (commands missing or wrong version in `/cass:doctor`):
```
/plugin uninstall cass@cass-marketplace
/plugin install cass@cass-marketplace --global
/reload-plugins
```

---

## Method C — Per session (one-off)

```bash
claude --plugin-dir /path/to/cass-claude-code
```

---

## Verify

Open any project in Claude Code, then:

```
/cass:doctor
```

Check the version shown matches the latest release. All checks green = ready to use.

---

## First time in a project

```
/cass:init my-app
```

See [[Getting-Started]] for the full walkthrough.

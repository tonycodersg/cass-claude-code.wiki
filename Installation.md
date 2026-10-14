# Installation

## Prerequisites

| Tool | Required | Install |
|---|---|---|
| [Claude Code](https://claude.ai/code) | Yes | — |
| [GitHub CLI (`gh`)](https://cli.github.com) | Yes | `brew install gh && gh auth login` |
| [uv / uvx](https://astral.sh/uv) | Yes | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Atlassian MCP | Optional | For Jira integration in `/cass:plan` |

---

## Install via Marketplace (recommended)

```
/plugin install cass@cass-marketplace --global
/reload-plugins
```

---

## Install via Clone

```bash
# Latest stable (v0.8.3)
git clone --branch v0.8.3 https://github.com/tonycodersg/cass-claude-code ~/.claude/plugins/cass

# Or track latest
git clone https://github.com/tonycodersg/cass-claude-code ~/.claude/plugins/cass
```

Loads automatically in every Claude Code session. No restart needed.

---

## Per session (one-off)

```bash
claude --plugin-dir /path/to/cass-claude-code
```

---

## Verify

Open any project in Claude Code, then:

```
/cass:doctor
```

All checks green = ready to use.

---

## Update

**Clone:**
```bash
cd ~/.claude/plugins/cass && git pull
```

**Marketplace:**
```
/plugin update cass@cass-marketplace
/reload-plugins
```

If the marketplace cache is stuck on an old version, reinstall fresh:
```
/plugin uninstall cass@cass-marketplace
/plugin install cass@cass-marketplace --global
/reload-plugins
```

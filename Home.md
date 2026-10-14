# cass — Claude Code Plugin

> A global plugin that brings a structured **plan → build → review** pipeline to any project.

**Latest stable: [v0.8.3](https://github.com/tonycodersg/cass-claude-code/releases/tag/v0.8.3)**

---

## Pages

- [[Installation]] — prerequisites, install steps, marketplace vs clone
- [[Getting-Started]] — first project setup, full workflow walkthrough
- [[Commands-Reference]] — every `/cass:*` command with examples
- [[Customising-cass]] — `.cass/` folder, overrides, post-PR hooks
- [[Troubleshooting]] — common issues and fixes
- [[Changelog]] — release history

---

## How it works

```
PO      /cass:plan       requirement → risk-assessed plan → ticket / MD file
Dev     /cass:dev-feat   plan → feature branch + worktree → SWE agents
        /cass:commit     semantic commit with co-author footer
        /cass:pr         create PR → fires post-PR callback hook
        /cass:review     P1 / P2 / P3 code review findings
        /cass:clean-wt   remove merged worktrees
Setup   /cass:init       prerequisite check + project config + templates
        /cass:doctor     health check — shows installed version
        /cass:eject      remove all cass config from a repo
```

Agents work in isolated git worktrees — your main branch never changes.

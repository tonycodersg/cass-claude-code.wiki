<p align="center">
  <img src="https://raw.githubusercontent.com/tonycodersg/cass-claude-code/master/assets/logo.png" width="100" alt="cass logo" />
</p>

# cass — Claude Code Plugin

> A global plugin that brings a structured **plan → build → review** pipeline to any project.

**Latest stable: [v0.9.1](https://github.com/tonycodersg/cass-claude-code/releases/tag/v0.9.1)**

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
          --god          zero-touch: SWE writes plan, implements, reviews, comments ticket
          --architect    SA reviews plan first, then --god flow
          --full         --architect + fix-review loop until clean (max 3 cycles)
        /cass:commit     semantic commit with co-author footer
        /cass:pr         create PR → fires post-PR callback hook
        /cass:review     P1/P2/P3 findings + PR comment thread status (resolved/unresolved)
        /cass:clean-wt   remove merged worktrees
Setup   /cass:init       prerequisite check + project config + templates + cass-bot setup
        /cass:doctor     health check — shows installed version
        /cass:customize  scaffold .cass/ override package
        /cass:eject      remove all cass config from a repo
        /cass:test       13-step smoke test
```

Agents work in isolated git worktrees — your main branch never changes.

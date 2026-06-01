---
description: "코드베이스를 분석해 계층형 AGENTS.md 문서로 초기화합니다"
---

# OMC deepinit

This compatibility command keeps `/oh-my-claudecode:deepinit` available without loading the full `deepinit` skill description in every Claude Code session.

## Dispatch

1. Read the full bundled skill instructions from the active OMC plugin/install: `skills/deepinit/SKILL.md`.
2. Follow that SKILL.md exactly, treating the user's arguments as:

```text
$ARGUMENTS
```

If the file is not directly readable from the current working directory, locate it under the active `CLAUDE_PLUGIN_ROOT`/`OMC_PLUGIN_ROOT`, package root, or installed OMC plugin directory, then continue.

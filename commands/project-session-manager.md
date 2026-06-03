---
description: "worktree와 선택적 tmux 세션으로 프로젝트 작업 환경을 관리합니다"
---

# OMC project-session-manager

이 호환성 명령은 모든 Claude Code 세션에서 전체 `project-session-manager` 스킬 설명을 불러오지 않고도 `/oh-my-claudecode:project-session-manager`을 사용할 수 있게 유지합니다.

## Dispatch

1. 활성 OMC 플러그인/설치에서 번들된 전체 스킬 지침을 읽습니다: `skills/project-session-manager/SKILL.md`.
2. 해당 SKILL.md를 정확히 따르며, 사용자 인자는 다음으로 취급합니다:

```text
$ARGUMENTS
```

현재 작업 디렉터리에서 파일을 직접 읽을 수 없으면 활성 `CLAUDE_PLUGIN_ROOT`/`OMC_PLUGIN_ROOT`, 패키지 루트 또는 설치된 OMC 플러그인 디렉터리 아래에서 찾은 뒤 계속합니다.

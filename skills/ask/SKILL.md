---
name: ask
description: "omc ask로 Claude, Codex, Gemini 외부 조언자를 안전하게 호출하고 산출물을 저장합니다"
---

# Ask

OMC의 canonical advisor skill을 사용해 prompt를 로컬 Claude, Codex, Gemini CLI로 라우팅하고 결과를 ask artifact로 보존합니다.

## Usage

```bash
/oh-my-claudecode:ask <claude|codex|gemini> <question or task>
```

Examples:

```bash
/oh-my-claudecode:ask codex "review this patch from a security perspective"
/oh-my-claudecode:ask gemini "suggest UX improvements for this flow"
/oh-my-claudecode:ask claude "draft an implementation plan for issue #123"
```

## Routing

**필수 실행 경로 — 항상 이 명령을 사용합니다:**

```bash
omc ask {{ARGUMENTS}}
```

**raw provider CLI commands를 수동으로 구성하지 마십시오.** 이 스킬을 수행하기 위해 `codex`, `claude`, `gemini`를 직접 실행하지 마십시오. `omc ask` wrapper가 올바른 flag 선택, artifact persistence, provider-version compatibility를 자동으로 처리합니다. provider CLI flags를 수동 조립하면 부정확하거나 오래된 invocation이 만들어집니다.

## Requirements

- 선택한 local CLI가 설치되고 인증되어 있어야 합니다.
- 일치하는 명령으로 availability를 확인합니다:

```bash
claude --version
codex --version
gemini --version
```

## Artifacts

`omc ask`는 artifact를 다음 위치에 씁니다:

```text
.omc/artifacts/ask/<provider>-<slug>-<timestamp>.md
```

Task: {{ARGUMENTS}}

---
name: setup
description: "설치, 업데이트, doctor, MCP 요청을 올바른 OMC setup 흐름으로 라우팅합니다"
level: 2
---

# Setup

`/oh-my-claudecode:setup`을 통합 setup/configuration entrypoint로 사용합니다.

## Usage

```bash
/oh-my-claudecode:setup                # full setup wizard
/oh-my-claudecode:setup doctor         # installation diagnostics
/oh-my-claudecode:setup mcp            # MCP server configuration
/oh-my-claudecode:setup wizard --local # explicit wizard path
```

## Routing

설치/setup 질문이 즉시 올바른 흐름으로 들어가도록 요청을 **첫 번째 인자만** 기준으로 처리합니다:

- 인자 없음, `wizard`, `local`, `global`, 또는 `--force` -> 같은 remaining args로 `/oh-my-claudecode:omc-setup`에 route합니다
- `doctor` -> `doctor` token 뒤의 모든 인자를 `/oh-my-claudecode:omc-doctor`에 route합니다
- `mcp` -> `mcp` token 뒤의 모든 인자를 `/oh-my-claudecode:mcp-setup`에 route합니다

Examples:

```bash
/oh-my-claudecode:setup --local          # => /oh-my-claudecode:omc-setup --local
/oh-my-claudecode:setup doctor --json    # => /oh-my-claudecode:omc-doctor --json
/oh-my-claudecode:setup mcp github       # => /oh-my-claudecode:mcp-setup github
```

## Notes

- `/oh-my-claudecode:omc-setup`, `/oh-my-claudecode:omc-doctor`, `/oh-my-claudecode:mcp-setup`은 유효한 compatibility entrypoints로 남습니다.
- 새 documentation과 user guidance에서는 `/oh-my-claudecode:setup`을 선호합니다.

Task: {{ARGUMENTS}}

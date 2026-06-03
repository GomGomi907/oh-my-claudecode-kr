# 한국어 번역 버전 관리

이 포크는 `Yeachan-Heo/oh-my-claudecode`의 한국어 번역본을 관리하기 위한 저장소입니다.

## 현재 기준

| 항목 | 값 |
| --- | --- |
| 번역 버전 | `4.14.4-ko.4` |
| 대상 로케일 | `ko-KR` |
| 원본 저장소 | `Yeachan-Heo/oh-my-claudecode` |
| 한국어 포크 | `GomGomi907/oh-my-claudecode-kr` |
| 원본 패키지 버전 | `4.14.4` |
| 기준 커밋 | `ed7800dd73b9ef1811b6f777b2017baabda9962a` |
| 관리 시작일 | `2026-06-01` |

## 버전 규칙

한국어 번역 버전은 다음 형식을 사용합니다.

```text
<upstream-package-version>-ko.<translation-revision>
```

예시:

- `4.14.4-ko.1`: 원본 `4.14.4` 기준 첫 한국어 번역 관리판
- `4.14.4-ko.2`: 같은 원본 버전에서 slash command, skill, plugin 설명 메타데이터 한글화
- `4.14.4-ko.3`: README 상단에 Codex 기반 자동 번역 비공식 포크 고지 추가
- `4.14.4-ko.4`: command, skill, agent 본문 미번역 문장 1차 한글화
- `4.15.0-ko.1`: 원본이 `4.15.0`으로 올라간 뒤 새 기준으로 재동기화

## 동기화 절차

1. 원본 저장소 변경분을 확인합니다.
2. `package.json`의 원본 버전과 기준 커밋을 이 문서 및 `docs/translation-ko.manifest.json`에 반영합니다.
3. 사용자에게 바로 노출되는 한국어 문서부터 갱신합니다.
   - `README.ko.md`
   - 설치/설정/워크플로 문서
   - 릴리스 노트 또는 마이그레이션 문서
4. 코드, 빌드 산출물, 원본 영어 문서의 의미는 번역 목적으로 임의 변경하지 않습니다.
5. 커밋 메시지에는 어떤 원본 버전을 기준으로 번역을 맞췄는지 남깁니다.

## 현재 범위

- 루트 `README.ko.md`는 한국어 사용자 진입점입니다.
- `commands/*.md`, `skills/*/SKILL.md`, `agents/*.md`, `.claude-plugin/*.json`의 설명 메타데이터와 본문은 한국어 자동완성/목록 표시 및 에이전트 안내를 위한 관리 대상입니다.
- 이 문서와 `docs/translation-ko.manifest.json`은 번역 기준점을 고정합니다.
- 아직 완전히 검수되지 않은 문장은 원본 의미 보존을 우선하며, 자연스러운 한국어 표현은 후속 `-ko.N` 패치에서 다듬습니다.

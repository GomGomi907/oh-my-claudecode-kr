---
name: cancel
aliases: [cancel-ralph]
description: "활성 OMC 모드(autopilot, ralph, ultrawork, ultraqa, team 등)를 취소합니다"
argument-hint: "[--force|--all]"
level: 2
---

# Cancel 스킬

활성 OMC 모드를 감지하고 취소하는 지능형 취소 기능입니다.

**cancel 스킬은 어떤 OMC 모드든 완료하고 종료하는 표준 방법입니다.**
stop hook이 작업 완료를 감지하면, 적절한 상태 정리를 위해 이 스킬을 호출하라고 LLM에 지시합니다. cancel이 실패하거나 중단되면 `--force` 플래그로 다시 시도하거나, 최후의 수단으로 2시간 비활성 시간 초과를 기다리십시오.

## 하는 일

활성화된 모드를 자동으로 감지해 취소합니다:
- **Autopilot**: workflow를 중지하고, 재개를 위해 진행 상태를 보존합니다
- **Ralph**: 지속 루프를 중지하고, 해당되는 경우 연결된 ultrawork를 정리합니다
- **Ultrawork**: 독립 실행이든 연결 실행이든 병렬 실행을 중지합니다
- **UltraQA**: QA 순환 workflow를 중지합니다
- **Swarm**: 조정된 agent swarm을 중지하고, 확보한 task를 해제합니다
- **Ultrapilot**: 병렬 autopilot worker를 중지합니다
- **Pipeline**: 순차 agent pipeline을 중지합니다
- **Team**: 모든 teammate에게 shutdown_request를 보내고, 응답을 기다린 다음, TeamDelete를 호출하고, 존재하면 연결된 ralph를 정리합니다
- **Team+Ralph (linked)**: 먼저 team을 취소한 뒤(정상 종료), ralph 상태를 정리합니다. 연결된 상태에서 ralph를 취소하면 team도 먼저 취소됩니다.

## 사용법

```
/oh-my-claudecode:cancel
```

또는 이렇게 말하십시오: "cancelomc", "stopomc"

## 중요: 지연 도구 처리

state management tools (`state_clear`, `state_read`, `state_write`, `state_list_active`,
`state_get_status`)는 Claude Code가 **지연 도구**로 등록할 수 있습니다. 어떤 state tool을 호출하기 전에 반드시 `ToolSearch`를 통해
먼저 모두 로드해야 합니다:

```
ToolSearch(query="select:mcp__plugin_oh-my-claudecode_t__state_clear,mcp__plugin_oh-my-claudecode_t__state_read,mcp__plugin_oh-my-claudecode_t__state_write,mcp__plugin_oh-my-claudecode_t__state_list_active,mcp__plugin_oh-my-claudecode_t__state_get_status")
```

`state_clear`를 사용할 수 없거나 실패하면, 이 **bash fallback**을 **stop hook 루프에서 벗어나기 위한 비상 탈출구**로 사용하십시오. 이것은 cancel 흐름의 완전한 대체가 아닙니다. 단지 세션을 막고 있는 state file을 제거할 뿐입니다. 연결된 모드들(예: ralph→ultrawork,
autopilot→ralph/ultraqa)은 모드마다 한 번씩 fallback을 실행해 별도로 정리해야 합니다.

`MODE`를 특정 모드로 바꾸십시오(예: `ralplan`, `ralph`, `ultrawork`, `ultraqa`).

**경고:** 이 fallback을 `autopilot` 또는 `omc-teams`에는 사용하지 마십시오. Autopilot은 재개 데이터를 보존하기 위해
`state_write(active=false)`가 필요합니다. omc-teams는 파일 삭제만으로는 처리할 수 없는 tmux session 정리가 필요합니다.

```bash
# Fallback: direct file removal when state_clear MCP tool is unavailable
SESSION_ID="${CLAUDE_SESSION_ID:-${CLAUDECODE_SESSION_ID:-}}"
REPO_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || { d="$PWD"; while [ "$d" != "/" ] && [ ! -d "$d/.omc" ]; do d="$(dirname "$d")"; done; echo "$d"; })"

# Cross-platform SHA-256 (macOS: shasum, Linux: sha256sum)
sha256portable() { printf '%s' "$1" | (sha256sum 2>/dev/null || shasum -a 256) | cut -c1-16; }

# Resolve state directory (supports OMC_STATE_DIR centralized storage)
if [ -n "${OMC_STATE_DIR:-}" ]; then
  # Mirror getProjectIdentifier() from worktree-paths.ts
  SOURCE="$(git remote get-url origin 2>/dev/null || echo "$REPO_ROOT")"
  HASH="$(sha256portable "$SOURCE")"
  DIR_NAME="$(basename "$REPO_ROOT" | sed 's/[^a-zA-Z0-9_-]/_/g')"
  OMC_STATE="$OMC_STATE_DIR/${DIR_NAME}-${HASH}/state"
  [ ! -d "$OMC_STATE" ] && { echo "ERROR: State dir not found at $OMC_STATE" >&2; exit 1; }
elif [ "$REPO_ROOT" != "/" ] && [ -d "$REPO_ROOT/.omc" ]; then
  OMC_STATE="$REPO_ROOT/.omc/state"
else
  echo "ERROR: Could not locate .omc state directory" >&2
  exit 1
fi
MODE="ralplan"  # <-- replace with the target mode

# Clear session-scoped state for the specific mode
if [ -n "$SESSION_ID" ] && [ -d "$OMC_STATE/sessions/$SESSION_ID" ]; then
  rm -f "$OMC_STATE/sessions/$SESSION_ID/${MODE}-state.json"
  rm -f "$OMC_STATE/sessions/$SESSION_ID/${MODE}-stop-breaker.json"
  rm -f "$OMC_STATE/sessions/$SESSION_ID/skill-active-state.json"
  # Write cancel signal so stop hook detects cancellation in progress
  NOW_ISO="$(date -u +"%Y-%m-%dT%H:%M:%SZ")"
  EXPIRES_ISO="$(date -u -d "+30 seconds" +"%Y-%m-%dT%H:%M:%SZ" 2>/dev/null || python3 - <<'PY'\nfrom datetime import datetime, timedelta, timezone\nprint((datetime.now(timezone.utc) + timedelta(seconds=30)).strftime('%Y-%m-%dT%H:%M:%SZ'))\nPY\n)"
  printf '{"active":true,"requested_at":"%s","expires_at":"%s","mode":"%s","source":"bash_fallback"}' \
    "$NOW_ISO" "$EXPIRES_ISO" "$MODE" > "$OMC_STATE/sessions/$SESSION_ID/cancel-signal-state.json"
fi

# Clear legacy state only if no session ID (avoid clearing another session's state)
if [ -z "$SESSION_ID" ]; then
  rm -f "$OMC_STATE/${MODE}-state.json"
fi
```

## 자동 감지

`/oh-my-claudecode:cancel`은 세션 인식 state contract를 따릅니다:
- 기본적으로 이 명령은 `state_list_active`와 `state_get_status`를 통해 현재 세션을 검사하고, 어떤 모드가 활성인지 알아내기 위해 `.omc/state/sessions/{sessionId}/…`를 탐색합니다.
- session id가 제공되었거나 이미 알려진 경우, 그 session-scoped 경로가 권위 있는 기준입니다. `.omc/state/*.json`의 레거시 파일은 session id가 없거나 비어 있을 때만 호환성 대체 수단으로 참조합니다.
- Swarm은 session-scoped가 아닌 공유 SQLite/marker 모드(`.omc/state/swarm.db` / `.omc/state/swarm-active.marker`)입니다.
- 기본 정리 흐름은 `state_clear`를 session id와 함께 호출해 일치하는 session 파일만 제거합니다. 모드는 원래 세션에 계속 묶여 있습니다.

활성 모드는 여전히 의존성 순서대로 취소됩니다:
1. Autopilot (연결된 ralph/ultraqa/ 정리를 포함)
2. Ralph (연결된 ultrawork 또는 )
3. Ultrawork (독립 실행)
4. UltraQA (독립 실행)
5. Swarm (독립 실행)
6. Ultrapilot (독립 실행)
7. Pipeline (독립 실행)
8. Team (Claude Code native)
9. OMC Teams (tmux CLI workers)
10. Plan Consensus (독립 실행)
11. Self-Improve (독립 실행 — state를 정리하고, orphan worktree를 청소하며, resume를 위해 iteration_state를 보존하고, resolved `<self-improve-root>/state/agent-settings.json`에 status: "user_stopped"를 설정합니다. 새 실행은 `.omc/self-improve/topics/<topic-slug>/`를 사용하며, 평면 `.omc/self-improve/`는 레거시 single-track resume에 한해 유지됩니다)

## 강제 전체 정리

모든 session과 레거시 artifact를 지워 작업공간을 완전히 초기화해야 할 때는 `--force` 또는 `--all`을 사용하십시오.

```
/oh-my-claudecode:cancel --force
```

```
/oh-my-claudecode:cancel --all
```

내부 단계:
1. `state_list_active`가 `.omc/state/sessions/{sessionId}/…`를 열거하여 알려진 모든 session을 찾습니다.
2. `state_clear`가 session마다 한 번씩 실행되어 해당 session의 파일을 제거합니다.
3. session id 없이 실행하는 전역 `state_clear`는 `.omc/state/*.json`, `.omc/state/swarm*.db` 및 호환성 artifact(목록 참조)를 제거합니다.
4. 팀 artifact(`~/.claude/teams/*/`, `~/.claude/tasks/*/`, `.omc/state/team-state.json`)는 레거시 fallback의 일부로 최선의 노력으로 정리됩니다.
   - 네이티브 team을 취소해도 omc-teams state에는 영향을 주지 않으며, 그 반대도 마찬가지입니다.

모든 `state_clear` 명령은 `session_id` 인수를 존중하므로, force mode에서도 레거시 파일을 삭제하기 전에 항상 session-aware 경로를 먼저 사용합니다.

레거시 호환성 목록 (`--force`/`--all`에서만 제거됨):
- `.omc/state/autopilot-state.json`
- `.omc/state/ralph-state.json`
- `.omc/state/ralph-plan-state.json`
- `.omc/state/ralph-verification.json`
- `.omc/state/ultrawork-state.json`
- `.omc/state/ultraqa-state.json`
- `.omc/state/swarm.db`
- `.omc/state/swarm.db-wal`
- `.omc/state/swarm.db-shm`
- `.omc/state/swarm-active.marker`
- `.omc/state/swarm-tasks.db`
- `.omc/state/ultrapilot-state.json`
- `.omc/state/ultrapilot-ownership.json`
- `.omc/state/pipeline-state.json`
- `.omc/state/omc-teams-state.json`
- `.omc/state/plan-consensus.json`
- `.omc/state/ralplan-state.json`
- `.omc/state/boulder.json`
- `.omc/state/hud-state.json`
- `.omc/state/subagent-tracking.json`
- `.omc/state/subagent-tracker.lock`
- `.omc/state/rate-limit-daemon.pid`
- `.omc/state/rate-limit-daemon.log`
- `.omc/state/checkpoints/` (directory)
- `.omc/state/sessions/` (empty directory cleanup after clearing sessions)

## 구현 단계

이 스킬을 호출하면:

### 1. 인수 파싱

```bash
# Check for --force or --all flags
FORCE_MODE=false
if [[ "$*" == *"--force"* ]] || [[ "$*" == *"--all"* ]]; then
  FORCE_MODE=true
fi
```

### 2. 활성 모드 감지

이 스킬은 이제 하드코딩된 파일 경로가 아니라 session-aware state contract에 의존합니다:
1. `state_list_active`를 호출해 `.omc/state/sessions/{sessionId}/…`를 열거하고, 활성 session을 모두 찾아냅니다.
2. 각 session id에 대해 `state_get_status`를 호출해 어떤 모드가 실행 중인지(`autopilot`, `ralph`, `ultrawork` 등), 그리고 종속 모드가 있는지 확인합니다.
3. `/oh-my-claudecode:cancel`에 `session_id`가 제공되면 legacy fallback은 완전히 건너뛰고 그 session path 안에서만 동작합니다. 그렇지 않으면 state tools가 활성 session을 보고하지 않을 때만 `.omc/state/*.json`의 레거시 파일을 참조합니다. Swarm은 session scoping 밖에 있는 공유 SQLite/marker 모드입니다.
4. 이 문서의 어떤 취소 로직도 state tools로 발견한 의존성 순서를 반영합니다(autopilot → ralph → …).

### 3A. Force Mode (if --force or --all)

Force mode를 사용해 `state_clear`를 통해 모든 session과 레거시 artifact를 제거하십시오. 직접 file removal은 state tools가 활성 session이 없다고 보고할 때만 레거시 정리용으로 사용합니다.

### 3B. Smart Cancellation (default)

#### Team이 활성화된 경우 (Claude Code native)

`${CLAUDE_CONFIG_DIR:-~/.claude}/teams/`에 있는 config file을 확인해 team을 감지합니다:

```bash
# Check for active teams
TEAM_CONFIGS=$(find "${CLAUDE_CONFIG_DIR:-$HOME/.claude}"/teams -name config.json -maxdepth 2 2>/dev/null)
```

**2단계 취소 프로토콜:**

**1단계: 정상 종료**
```
For each team found in ${CLAUDE_CONFIG_DIR:-~/.claude}/teams/:
  1. Read config.json to get team_name and members list
  2. For each non-lead member:
     a. Send shutdown_request via SendMessage
     b. Wait up to 15 seconds for shutdown_response
     c. If response received: member terminates and is auto-removed
     d. If timeout: mark member as unresponsive, continue to next
  3. Log: "Graceful pass: X/Y members responded"
```

**2단계: 재조정**
```
After graceful pass:
  1. Re-read config.json to check remaining members
  2. If only lead remains (or config is empty): proceed to TeamDelete
  3. If unresponsive members remain:
     a. Wait 5 more seconds (they may still be processing)
     b. Re-read config.json again
     c. If still stuck: attempt TeamDelete anyway
     d. If TeamDelete fails: report manual cleanup path
```

**TeamDelete + 정리:**
```
  1. Call TeamDelete() — removes ~/.claude/teams/{name}/ and ~/.claude/tasks/{name}/
  2. Clear team state: state_clear(mode="team")
  3. Check for linked ralph: state_read(mode="ralph") — if linked_team is true:
     a. Clear ralph state: state_clear(mode="ralph")
     b. Clear linked ultrawork if present: state_clear(mode="ultrawork")
  4. Run orphan scan (see below)
  5. Emit structured cancel report
```

**고아 감지 (정리 후):**

TeamDelete 이후 agent process가 남아 있지 않은지 확인합니다:
```bash
node "${CLAUDE_PLUGIN_ROOT}/scripts/cleanup-orphans.mjs" --team-name "{team_name}"
```

고아 scanner는 다음을 수행합니다:
1. 삭제된 team과 `--team-name`이 일치하는 process가 있는지 `ps aux`(Unix) 또는 `tasklist`(Windows)를 확인합니다
2. team config가 더 이상 존재하지 않는 각 고아에 대해 SIGTERM을 보내고, 5초를 기다린 뒤, 아직 살아 있으면 SIGKILL을 보냅니다
3. 정리 결과를 JSON으로 보고합니다

죽이지 않고 확인하려면 `--dry-run`을 사용하십시오. 이 scanner는 여러 번 실행해도 안전합니다.

**구조화된 취소 보고서:**
```
Team "{team_name}" cancelled:
  - Members signaled: N
  - Responses received: M
  - Unresponsive: K (list names if any)
  - TeamDelete: success/failed
  - Manual cleanup needed: yes/no
    Path: ~/.claude/teams/{name}/ and ~/.claude/tasks/{name}/
```

**구현 노트:** cancel 스킬은 bash script가 아니라 LLM이 실행합니다. 활성 team을 감지하면 다음을 수행하십시오:
1. 활성 team을 찾기 위해 `${CLAUDE_CONFIG_DIR:-~/.claude}/teams/*/config.json`을 읽습니다
2. 여러 team이 있으면 가장 오래된 것부터(`createdAt` 기준) 취소합니다
3. 각 non-lead member에 대해 `SendMessage(type: "shutdown_request", recipient: member-name, content: "Cancelling")`를 호출합니다
4. shutdown 응답을 잠시 기다립니다(멤버당 15초 timeout)
5. 남은 member가 있는지 확인하려고 config.json을 다시 읽습니다(reconciliation pass)
6. 정리를 위해 `TeamDelete()`를 호출합니다
7. team state를 지웁니다: `state_clear(mode="team", session_id)`
8. 구조화된 요약을 사용자에게 보고합니다

#### Autopilot이 활성화된 경우

Autopilot은 연결된 ralph와 ultraqa를 포함해 자체 정리를 처리합니다.

1. 현재 phase를 얻기 위해 `state_read(mode="autopilot", session_id)`로 autopilot state를 읽습니다
2. `state_read(mode="ralph", session_id)`로 연결된 ralph를 확인합니다:
   - ralph가 활성이고 `linked_ultrawork: true`이면 먼저 ultrawork를 정리합니다: `state_clear(mode="ultrawork", session_id)`
   - ralph를 정리합니다: `state_clear(mode="ralph", session_id)`
3. `state_read(mode="ultraqa", session_id)`로 연결된 ultraqa를 확인합니다:
   - 활성 상태이면 정리합니다: `state_clear(mode="ultraqa", session_id)`
4. `state_write(mode="autopilot", session_id, state={active: false, ...existing})`로 autopilot을 inactive로 표시합니다(resume를 위해 state 보존)

#### Ralph가 활성화된 경우 (Autopilot은 아님)

1. 연결된 ultrawork를 확인하기 위해 `state_read(mode="ralph", session_id)`로 ralph state를 읽습니다
2. `linked_ultrawork: true`이면:
   - `linked_to_ralph: true`를 확인하기 위해 ultrawork state를 읽습니다
   - 연결되어 있으면 ultrawork를 정리합니다: `state_clear(mode="ultrawork", session_id)`
3. ralph를 정리합니다: `state_clear(mode="ralph", session_id)`

#### Ultrawork가 활성화된 경우 (독립 실행, 연결되지 않음)

1. `state_read(mode="ultrawork", session_id)`로 ultrawork state를 읽습니다
2. `linked_to_ralph: true`이면 대신 ralph를 취소하라고 사용자에게 경고합니다(연쇄 취소됨)
3. 그렇지 않으면 정리합니다: `state_clear(mode="ultrawork", session_id)`

#### UltraQA가 활성화된 경우 (독립 실행)

직접 지웁니다: `state_clear(mode="ultraqa", session_id)`

#### 활성 모드 없음

보고: "활성 OMC 모드가 감지되지 않았습니다. 그래도 모든 state file을 지우려면 --force를 사용하십시오."

## 구현 노트

cancel 스킬은 다음 순서로 실행됩니다:
1. `--force` / `--all` 플래그를 파싱해, 정리가 모든 session으로 확장되어야 하는지 아니면 현재 session id에만 한정되어야 하는지 추적합니다.
2. `state_list_active`를 사용해 알려진 session id를 열거하고, `state_get_status`를 사용해 각 session의 활성 모드(`autopilot`, `ralph`, `ultrawork` 등)를 알아냅니다.
3. 기본 모드에서는 해당 `session_id`와 함께 `state_clear`를 호출해 그 session의 파일만 제거한 뒤, state tool 신호를 바탕으로 모드별 정리(autopilot → ralph → …)를 수행합니다.
4. force mode에서는 활성 session마다 반복하며 `state_clear`를 호출한 다음, `session_id` 없이 전역 `state_clear`를 실행해 레거시 파일(`.omc/state/*.json`, 호환성 artifact)을 제거하고 성공을 보고합니다. Swarm은 session scoping 밖에 있는 공유 SQLite/marker 모드입니다.
5. 팀 artifact(`~/.claude/teams/*/`, `~/.claude/tasks/*/`, `.omc/state/team-state.json`)는 레거시/global 패스 중에 호출되는 최선의 노력 정리 항목으로 유지됩니다.
6. **항상** 마지막 단계로 skill-active state를 지우십시오. 어떤 모드가 활성화되어 있었는지, 또는 `--force`를 사용했는지와 관계없이 다음을 수행합니다:
   ```
   state_clear(mode="skill-active", session_id)
   ```
   이렇게 해야 오래된 `skill-active-state.json` 때문에 stop hook이 cancel 이후에도 skill-protection reinforcement를 계속 발동하지 않습니다. issue #2118을 참조하십시오.

state tools는 항상 `session_id` 인수를 존중하므로, force mode에서도 레거시 compatibility-only state를 삭제하기 전에 session-scoped 경로를 먼저 지웁니다.

아래의 모드별 하위 섹션은 state-wide 작업이 끝난 뒤 각 handler가 수행하는 추가 정리를 설명합니다.
## 메시지 참조

| 모드 | 성공 메시지 |
|------|-------------|
| Autopilot | "Autopilot가 phase: {phase}에서 취소되었습니다. 진행 상태는 재개를 위해 보존되었습니다." |
| Ralph | "Ralph가 취소되었습니다. 지속 모드가 비활성화되었습니다." |
| Ultrawork | "Ultrawork가 취소되었습니다. 병렬 실행 모드가 비활성화되었습니다." |
| UltraQA | "UltraQA가 취소되었습니다. QA 순환 workflow가 중지되었습니다." |
| Swarm | "Swarm이 취소되었습니다. 조정된 agent가 중지되었습니다." |
| Ultrapilot | "Ultrapilot가 취소되었습니다. 병렬 autopilot worker가 중지되었습니다." |
| Pipeline | "Pipeline이 취소되었습니다. 순차 agent chain이 중지되었습니다." |
| Team | "Team이 취소되었습니다. teammate가 종료되고 정리되었습니다." |
| Plan Consensus | "Plan Consensus가 취소되었습니다. 계획 세션이 종료되었습니다." |
| Force | "모든 OMC 모드가 지워졌습니다. 새로 시작하실 수 있습니다." |
| None | "활성 OMC 모드가 감지되지 않았습니다." |

## 보존되는 항목

| 모드 | 보존되는 state | 재개 명령 |
|------|----------------|----------|
| Autopilot | 예 (phase, files, spec, plan, verdicts) | `/oh-my-claudecode:autopilot` |
| Ralph | 아니오 | N/A |
| Ultrawork | 아니오 | N/A |
| UltraQA | 아니오 | N/A |
| Swarm | 아니오 | N/A |
| Ultrapilot | 아니오 | N/A |
| Pipeline | 아니오 | N/A |
| Plan Consensus | 예 (plan 파일 경로가 보존됨) | N/A |

## 참고

- **의존성 인식**: Autopilot 취소는 Ralph와 UltraQA를 함께 정리합니다
- **연결 인식**: Ralph 취소는 연결된 Ultrawork를 정리합니다
- **안전함**: 연결된 Ultrawork만 지우고, 독립적인 Ultrawork는 보존합니다
- **로컬 전용**: `.omc/state/` 디렉터리의 state file만 지웁니다
- **재개 친화적**: Autopilot state는 원활한 재개를 위해 보존됩니다
- **팀 인식**: 네이티브 Claude Code team을 감지해 정상 종료를 수행합니다

## MCP Worker 정리

모드를 취소할 때 MCP worker(팀 브리지 daemon)를 생성했을 수 있다면, cancel 스킬은 다음도 수행해야 합니다:

1. **활성 MCP worker 확인**: `.omc/state/team-bridge/{team}/*.heartbeat.json`의 heartbeat file을 찾습니다
2. **shutdown signal 전송**: 각 활성 worker에 대해 shutdown signal file을 씁니다
3. **tmux session 종료**: 각 worker마다 `tmux kill-session -t omc-team-{team}-{worker}`를 실행합니다
4. **heartbeat file 정리**: 해당 team의 모든 heartbeat file을 제거합니다
5. **shadow registry 정리**: `.omc/state/team-mcp-workers.json`을 제거합니다

### 강제 정리 추가 항목

`--force`를 사용할 때는 다음도 정리합니다:
```bash
rm -rf .omc/state/team-bridge/       # Heartbeat files
rm -f .omc/state/team-mcp-workers.json  # Shadow registry
# Kill all omc-team-* tmux sessions
tmux list-sessions -F '#{session_name}' 2>/dev/null | grep '^omc-team-' | while read s; do tmux kill-session -t "$s" 2>/dev/null; done
```

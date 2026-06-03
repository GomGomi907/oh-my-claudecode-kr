---
name: omc-plan
description: "선택적 인터뷰 워크플로를 포함한 전략적 계획을 작성합니다"
argument-hint: "[--direct|--consensus|--review] [--interactive] [--deliberate] <task description>"
pipeline: [deep-interview]
handoff-policy: approval-required
handoff: .omc/plans/ralplan-*.md
level: 4
---

<Purpose>
Plan은 지능적 상호작용을 통해 포괄적이고 실행 가능한 작업 계획을 작성합니다. 요청이 넓어서 사용자 인터뷰가 필요한지, 아니면 세부가 충분해서 직접 계획하면 되는지 자동으로 감지하며, 합의 모드(Planner/Architect/Critic 반복 루프와 RALPLAN-DR 구조화 숙의)와 검토 모드(기존 계획에 대한 Critic 평가)를 지원합니다.
</Purpose>

<Use_When>

- 사용자가 구현 전에 계획을 원할 때 -- "plan this", "plan the", "let's plan"
- 모호한 아이디어에 대해 구조화된 요구사항 수집이 필요할 때
- 기존 계획을 검토하길 원할 때 -- "review this plan", `--review`
- 계획에 대해 여러 관점의 합의를 원할 때 -- `--consensus`, "ralplan"
- 작업 범위가 넓거나 모호해서 코드 작성 전에 범위를 정해야 할 때
  </Use_When>

<Do_Not_Use_When>

- 사용자가 자율적인 end-to-end 실행을 원할 때 -- 대신 `autopilot`을 사용
- 명확한 작업을 바로 코딩 시작하려 할 때 -- 대신 `ralph`를 사용하거나 executor에 위임
- 직접 답할 수 있는 간단한 질문일 때 -- 그냥 답변
- 범위가 분명한 단일 수정일 때 -- 이 계획 모듈 대신 실행 스킬을 사용
  </Do_Not_Use_When>

<Why_This_Exists>
요구사항을 충분히 이해하지 않은 채 코드로 바로 들어가면 재작업, 범위 팽창, 엣지 케이스 누락이 발생합니다. Plan은 구조화된 요구사항 수집, 전문가 분석, 품질 게이트가 있는 계획을 제공해 실행이 탄탄한 기반에서 시작되도록 합니다. 합의 모드는 고위험 프로젝트에 대해 다중 관점 검증을 더합니다.
</Why_This_Exists>

<Execution_Policy>

- 요청의 구체성에 따라 인터뷰 모드와 직접 모드를 자동 감지합니다
- 인터뷰 중에는 한 번에 질문 하나만 묻습니다 -- 여러 질문을 묶지 않습니다
- 사용자에게 묻기 전에 `explore` 에이전트로 코드베이스 사실을 먼저 수집합니다
- 계획은 품질 기준을 충족해야 합니다: 주장 80%+가 파일/라인을 인용하고, 기준의 90%+가 테스트 가능해야 합니다
- 합의 모드는 기본적으로 완전 자동으로 실행됩니다; 초안 검토와 최종 승인 단계에서 사용자 프롬프트를 활성화하려면 `--interactive`를 추가합니다
- 합의 모드는 기본적으로 RALPLAN-DR short 모드를 사용합니다; `--deliberate`가 지정되었거나 요청이 고위험(인증/보안, 데이터 마이그레이션, 파괴적/비가역적 변경, 프로덕션 장애, 규정 준수/PII, 공개 API 파괴)을 명시하면 deliberate 모드로 전환합니다
- **계획/실행 경계:** 계획 모드는 컨텍스트를 조사하고 계획/스펙/제안 아티팩트만 작성합니다. 현재 턴 또는 구조화된 승인 UI를 통해 사용자가 명시적으로 실행을 승인하지 않았다면, 아티팩트를 반드시 `pending approval`로 표시해야 합니다. 명시적 실행 승인 전에는 변이형 셸 명령 실행, 소스 파일 수정, 커밋, 푸시, PR 열기, 실행 스킬 호출, 구현 작업 위임을 하면 안 됩니다.
- **Goal 워크플로 경계:** 계획이 Claude Code `/goal`, Ralph, Team, UltraQA, 또는 artifact-only Ultragoal를 비교할 때, 정확히 하나의 기본 loop authority를 식별하고 비결정적 경고 처리 대신 deterministic conflict policy `refuse`, `adopt_existing`, `artifact_only`를 사용해야 합니다. `/goal` 사실은 Claude Code/Anthropic 출처만 인용해야 하며(Claude Code `/goal` 문서: https://code.claude.com/docs/en/goal; Anthropic Claude Code changelog: https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md), 계획은 `/goal` evaluator가 독립적으로 명령을 실행하거나 파일을 읽는다고 주장하면 안 됩니다. 완료를 주장하기 전에는 반드시 표면화된 증거를 요구합니다.
- **Goal 워크플로 문서 대상:** 사용자 대면 비교에서는 예시를 `docs/shared/mode-selection-guide.md#goal-oriented-workflow-selection` 및 `docs/REFERENCE.md#goal-workflow-ux-goal-ralph-team-ultraqa-ultragoal`에 맞게 유지합니다.
  </Execution_Policy>

<Steps>

### 모드 선택

| 모드 | 트리거 | 동작 |
| --------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 인터뷰 | 넓은 요청의 기본값 | 광범위한 요청에 대한 대화형 요구사항 수집 |
| 직접 | `--direct`, 또는 세부 요청 | 인터뷰를 건너뛰고 계획을 바로 생성 |
| 합의 | `--consensus`, "ralplan" | Planner -> Architect -> Critic 루프를 RALPLAN-DR 구조화 숙의와 함께 합의에 도달할 때까지 반복 (기본은 short, 고위험은 `--deliberate`); `--interactive`를 추가하면 초안과 승인 단계에서 사용자 프롬프트 사용 |
| 검토 | `--review`, "review this plan" | 기존 계획에 대한 Critic 평가 |

### 인터뷰 모드 (광범위/모호한 요청)

1. **요청 분류**: 넓은 요청(모호한 동사, 구체적인 파일 없음, 3개 이상 영역에 걸침)은 인터뷰 모드를 트리거합니다
2. **집중된 질문 하나를 묻기**: 선호도, 범위, 제약에 대해 `AskUserQuestion`을 사용합니다
3. **코드베이스 사실을 먼저 수집**: "코드에서 어떤 패턴을 사용하나요?"라고 묻기 전에 `explore` 에이전트를 띄워 먼저 알아봅니다
4. **답변을 바탕으로 이어가기**: 각 질문은 이전 답변을 바탕으로 구성합니다
5. **Analyst**(Opus)를 숨은 요구사항, 엣지 케이스, 위험을 위해 상담합니다
6. **준비가 되면 계획 생성**: 사용자가 "create the plan", "I'm ready", "make it a work plan"라고 신호를 주면 계획을 만듭니다

### 직접 모드 (세부 요청)

1. **빠른 분석**: 선택적으로 간단한 Analyst 상담
2. **계획 생성**: 즉시 포괄적인 작업 계획 생성
3. **검토**(선택): 요청되면 Critic 검토

### 합의 모드 (`--consensus` / "ralplan")

**RALPLAN-DR 모드**: **Short**(기본, 범위가 제한된 구조)과 **Deliberate**(`--deliberate` 또는 명시적 고위험 요청용)가 있습니다. 두 모드 모두 동일한 Planner -> Architect -> Critic 순서와 동일한 `AskUserQuestion` 게이트를 사용합니다.

**Provider 재정의** (지원되는 provider CLI가 설치된 경우):

- `--architect codex` — Codex CLI를 사용할 수 있을 때 Architect 단계를 `omc ask codex --agent-prompt architect "..."`로 대체합니다. 구현이 무거운 아키텍처 검토에 사용합니다
- `--critic codex` — Codex CLI를 사용할 수 있을 때 Critic 단계를 `omc ask codex --agent-prompt critic "..."`로 대체합니다. 실행 전에 외부 검토를 추가할 때 사용합니다
- 요청한 provider를 사용할 수 없으면, 간단히 그 사실을 알리고 해당 단계에서는 기본 Claude Architect/Critic 단계로 계속합니다

**State 수명주기**: 영구 모드 stop hook은 `ralplan-state.json`을 사용해 합의 루프 동안 계속성을 강제합니다. 이 스킬은 반드시 이 상태를 관리해야 합니다:

- **진입 시**: 1단계 전에 `state_write(mode="ralplan", active=true, session_id=<current_session_id>)`를 호출합니다
- **실행으로 handoff할 때**(승인 → ralph/team): `state_write(mode="ralplan", active=false, session_id=<current_session_id>)`를 호출합니다. 이때 `state_clear`를 사용하지 마세요 — `state_clear`는 30초짜리 cancel 신호를 기록하여 모든 모드의 stop-hook 강제를 비활성화하고, 새로 시작한 실행 모드를 보호하지 못하게 합니다.
- **진짜 종료 시**(거부, 비대화형 계획 출력, 오류/중단): `state_clear(mode="ralplan", session_id=<current_session_id>)`를 호출합니다 — 뒤따를 실행 모드가 없으므로 cancel 신호 창은 무해합니다.
- 중간 단계(예: Critic 승인, 최대 반복 수 표시)에서는 지우지 마세요. 사용자가 여전히 "Request changes"를 선택할 수 있습니다.

정리하지 않으면 stop hook이 합의 워크플로가 끝난 뒤에도 `[RALPLAN - CONSENSUS PLANNING]` 강화 메시지로 이후 모든 중지를 막습니다. 다른 동시 세션의 상태를 지우지 않도록 항상 `session_id`를 전달하세요.

1. **Planner**가 초기 계획과 간결한 **RALPLAN-DR 요약**을 Architect 검토 전에 작성합니다. 요약에는 반드시 다음이 포함되어야 합니다:
   - **Principles** (3-5)
   - **Decision Drivers** (상위 3개)
   - **Viable Options** (2개 이상)과 각 옵션의 제한된 장단점
   - 유효한 옵션이 하나만 남았다면, 거부된 대안에 대한 명시적 **무효화 근거**
   - **deliberate 모드**에서는: **pre-mortem**(3가지 실패 시나리오)과 **확장된 테스트 계획**(unit / integration / e2e / observability)
2. **사용자 피드백** _(`--interactive` 전용)_: `--interactive`가 켜져 있으면, **반드시** `AskUserQuestion`을 사용해 초안 계획과 RALPLAN-DR Principles / Decision Drivers / Options 요약을 함께 제시해 초기 방향 정렬을 합니다. 옵션은 다음과 같습니다:
   - **Proceed to review** — Architect와 Critic에게 평가를 보냅니다
   - **Request changes** — 사용자 피드백을 반영해 1단계로 돌아갑니다
   - **Skip review** — 7단계의 최종 승인으로 바로 갑니다
     `--interactive`가 아니면 자동으로 검토 단계(3단계)로 진행합니다.
3. **Architect**는 `Task(subagent_type="oh-my-claudecode:architect", ...)`를 사용해 아키텍처의 건전성을 검토합니다. Architect 검토에는 반드시 가장 강한 steelman 반대 논거(선호 옵션에 대한 antithesis), 최소 한 가지 의미 있는 tradeoff 긴장, 그리고 가능하면 synthesis 경로가 포함되어야 합니다. deliberate 모드에서는 Architect가 원칙 위반을 명시적으로 표시해야 합니다. **4단계로 진행하기 전에 이 단계를 완료해야 합니다.** 3단계와 4단계를 병렬로 실행하지 마세요.
4. **Critic**은 품질 기준에 따라 평가합니다. `Task(subagent_type="oh-my-claudecode:critic", ...)`를 사용하며 3단계가 완료된 후에만 실행합니다. Critic은 원칙-옵션 일치성, 공정한 대안 탐색, 위험 완화의 명확성, 테스트 가능한 수락 기준, 구체적인 검증 단계를 확인해야 합니다. Critic은 피상적인 대안, 드라이버와의 모순, 모호한 위험, 약한 검증을 명시적으로 거부해야 합니다. deliberate 모드에서는 누락되었거나 약한 pre-mortem 또는 확장된 테스트 계획도 거부해야 합니다.
5. **재검토 루프**(최대 5회): Critic가 거부하면 다음 닫힌 루프를 실행합니다:
   a. Architect + Critic의 모든 거부 피드백을 수집합니다
   b. Planner에게 피드백을 넘겨 수정된 계획을 생성합니다
   c. 다시 3단계로 돌아가 Architect가 수정안을 검토합니다
   d. 다시 4단계로 돌아가 Critic이 수정안을 평가합니다
   e. Critic이 승인하거나 5회 반복에 도달할 때까지 반복합니다
   f. 5회에 도달했는데도 승인이 없으면, 전문가 합의가 이뤄지지 않았음을 알리며 최선 버전을 사용자에게 제시합니다
6. **개선사항 반영**: 리뷰어들이 제안과 함께 승인하면, 실행에 들어가기 전에 승인된 개선사항을 계획 파일에 모두 병합합니다. 최종 합의 출력에는 반드시 **ADR** 섹션이 포함되어야 하며, 다음 항목을 담아야 합니다: **Decision**, **Drivers**, **Alternatives considered**, **Why chosen**, **Consequences**, **Follow-ups**. 구체적으로:
   a. Architect와 Critic 응답에서 모든 개선 제안을 수집합니다
   b. 제안을 중복 제거하고 분류합니다
   c. `.omc/plans/`의 계획 파일을 승인된 개선사항으로 갱신합니다(누락된 세부 정보 추가, 단계 정교화, 수락 기준 강화, ADR 업데이트 등)
   d. 계획 끝에 짧은 변경 로그 섹션으로 어떤 개선이 반영되었는지 적습니다
7. Critic 승인을 받으면(개선사항이 반영된 상태), 명시적 실행 승인이 이미 확보되지 않았다면 계획 상태를 `pending approval`로 표시합니다. _(`--interactive` 전용)_ `--interactive`가 켜져 있으면, 다음 옵션으로 계획을 제시하기 위해 `AskUserQuestion`을 사용합니다:
   - **Approve execution via team** (권장) — 조정된 병렬 팀 에이전트(`/team`)를 통해 진행하겠다는 명시적 옵트인입니다. Team은 v4.1.7부터 표준 오케스트레이션 표면입니다.
   - **Approve execution via ralph** — ralph+ultrawork(순차 실행과 검증)으로 진행하겠다는 명시적 옵트인입니다.
   - **Compact then return for execution approval** — 먼저 컨텍스트 윈도우를 압축한 뒤(컨텍스트가 큰 경우 권장), 저장된 pending-approval 계획에서 멈추고 다시 한 번 실행 승인을 묻습니다.
   - **Request changes** — 사용자 피드백을 반영해 1단계로 돌아갑니다
   - **Reject** — 계획을 완전히 폐기합니다
     `--interactive`가 아니면 최종 계획을 `pending approval`로 표시해 출력하고, `state_clear(mode="ralplan", session_id=<current_session_id>)`를 호출한 뒤 중지합니다. 자동 실행하지 마세요.
8. _(`--interactive` 전용)_ 사용자는 구조화된 `AskUserQuestion` UI를 통해 선택합니다(승인을 평문으로 묻지 마세요). 사용자가 **Reject**를 선택하면 `state_clear(mode="ralplan", session_id=<current_session_id>)`를 호출하고 중지합니다.
9. 사용자 승인 시(`--interactive` 전용): 실행 스킬(ralph/team)을 호출하기 전에 반드시 `state_write(mode="ralplan", active=false, session_id=<current_session_id>)`를 호출해 stop hook이 실행 모드의 자체 강제를 방해하지 않도록 합니다. 여기서는 `state_clear`를 사용하지 마세요 — 새로 시작하는 모드의 강제를 비활성화하는 cancel 신호를 기록합니다.
   - **Approve execution via team**: 승인된 계획 경로를 `.omc/plans/`에서 가져와 `Skill("oh-my-claudecode:team")`을 호출해야 합니다. 직접 구현하지 마세요. team 스킬은 큰 작업을 위해 단계별 파이프라인 전반에서 병렬 에이전트를 조정합니다. 권장 기본 실행 경로입니다.
   - **Approve execution via ralph**: 승인된 계획 경로를 `.omc/plans/`에서 가져와 `Skill("oh-my-claudecode:ralph")`를 호출해야 합니다. 계획 에이전트에서는 소스 코드를 직접 수정하지 마세요. ralph 스킬은 ultrawork 병렬 에이전트를 통한 실행을 처리합니다.
   - **Compact then return for execution approval**: 먼저 `Skill("compact")`를 호출해 컨텍스트 윈도우를 압축한 다음(계획 동안 누적된 토큰 사용량을 줄임), 저장된 pending-approval 계획 경로와 함께 돌아와 ralph/team 실행 전에 새로 명시적 실행 승인을 다시 요구합니다. 이 경로는 계획 세션 후 컨텍스트 윈도우가 50% 이상 찼을 때 권장됩니다.

### 검토 모드 (`--review`)

1. `.omc/plans/`에서 계획 파일을 읽습니다
2. Critic을 통해 평가합니다 `Task(subagent_type="oh-my-claudecode:critic", ...)`
3. 판정 반환: APPROVED, REVISE(구체적 피드백 포함), REJECT(재계획 필요)

### 계획 출력 형식

모든 계획에는 다음이 포함됩니다:

- 요구사항 요약
- 수락 기준(테스트 가능)
- 구현 단계(파일 참조 포함)
- 위험과 완화책
- 검증 단계
- consensus/ralplan의 경우: **RALPLAN-DR 요약**(Principles, Decision Drivers, Options)
- consensus/ralplan 최종 출력의 경우: **ADR**(Decision, Drivers, Alternatives considered, Why chosen, Consequences, Follow-ups)
- deliberate consensus mode의 경우: **Pre-mortem(3 scenarios)**과 **Expanded Test Plan**(unit/integration/e2e/observability)

계획은 `.omc/plans/`에 저장됩니다. 초안은 `.omc/drafts/`로 갑니다.

</Steps>

<Tool_Usage>

- 선호도 질문(scope, priority, timeline, risk tolerance)에는 `AskUserQuestion`을 사용합니다 -- 클릭 가능한 UI를 제공합니다
- 정확한 값(포트 번호, 이름, 후속 명확화)이 필요한 질문에는 평문을 사용합니다
- 코드베이스 사실을 사용자에게 묻기 전에 `explore` 에이전트(Haiku, 30초 타임아웃)를 사용해 수집합니다
- 큰 범위의 계획 검증에는 `Task(subagent_type="oh-my-claudecode:planner", ...)`를 사용합니다
- 요구사항 분석에는 `Task(subagent_type="oh-my-claudecode:analyst", ...)`를 사용합니다
- 합의 및 검토 모드의 계획 검토에는 `Task(subagent_type="oh-my-claudecode:critic", ...)`를 사용합니다
- **중요 — consensus mode의 에이전트 호출은 반드시 순차적이어야 하며, 절대 병렬로 실행하면 안 됩니다.** Architect Task 결과를 기다린 다음에만 Critic Task를 발행하세요.
- consensus mode에서는 기본적으로 RALPLAN-DR short mode를 사용합니다; `--deliberate`가 지정되었거나 명시적 고위험 신호(인증/보안, 마이그레이션, 파괴적 변경, 프로덕션 장애, 규정 준수/PII, 공개 API 파괴)가 있으면 deliberate mode를 활성화합니다
- `--interactive`가 있는 consensus mode에서는 사용자 피드백 단계(2단계)와 최종 승인 단계(7단계)에 `AskUserQuestion`을 사용합니다 -- 승인 질문을 평문으로 하지 마세요. `--interactive`가 없으면 두 프롬프트를 건너뛰고 계획을 `pending approval`로 표시한 뒤 출력하고 중지합니다.
- `--interactive`가 있는 consensus mode에서 사용자가 명시적으로 승인하면 **반드시** 실행용으로 `Skill("oh-my-claudecode:ralph")` 또는 `Skill("oh-my-claudecode:team")`를 호출해야 합니다(9단계) -- planning agent에서 직접 구현하지 마세요
- 명시적 실행 승인 전에는 planning mode가 변이형 셸 명령 실행, 파일 수정, 커밋, 푸시, PR 열기, 실행 스킬 호출, 구현 작업 위임을 하면 안 됩니다. 컨텍스트를 조사하고 계획/스펙/제안 아티팩트를 초안 또는 갱신하는 것만 허용됩니다.
- 사용자가 7단계(`--interactive` 전용)에서 "Compact then return for execution approval"을 선택하면: 계획을 `pending approval`로 유지하고, `state_write(mode="ralplan", active=false, current_phase="pending_approval", session_id=<current_session_id>)`를 호출한 뒤 `Skill("compact")`를 호출해 누적된 계획 컨텍스트를 압축합니다. compact 후에는 ralph/team를 시작하기 전에 새로 명시적 실행 승인을 다시 받아야 하며, compact 이어서 자동으로 구현을 시작하면 안 됩니다.
- **중요 — Consensus mode state lifecycle**: 멈추기 또는 실행으로 handoff하기 전에 항상 ralplan 상태를 비활성화합니다. 실행으로 handoff하는 경로(승인 → ralph/team)에서는 `state_write(active=false)`를 사용하고, 진짜 종료 경로(거부, 오류)에서는 `state_clear`를 사용합니다. 새 실행 모드의 stop-hook 강제를 비활성화하므로, 실행 모드를 시작하기 전에 절대로 `state_clear`를 사용하지 마세요. `state_clear`는 30초 동안의 cancel 신호를 기록합니다.
  </Tool_Usage>

<Examples>
<Good>
적응형 인터뷰(질문 전에 코드베이스 사실을 수집):
```
Planner: [explore agent를 띄움: "find authentication implementation"]
Planner: [수신: "Auth is in src/auth/ using JWT with passport.js"]
Planner: "I see you're using JWT authentication with passport.js in src/auth/.
         For this new feature, should we extend the existing auth or add a separate auth flow?"
```
좋은 이유: 코드베이스 관련 질문에 먼저 답한 뒤, 그 정보를 바탕으로 선호도 질문을 합니다.
</Good>

<Good>
한 번에 질문 하나만:
```
Q1: "What's the main goal?"
A1: "Improve performance"
Q2: "For performance, what matters more -- latency or throughput?"
A2: "Latency"
Q3: "For latency, are we optimizing for p50 or p99?"
```
좋은 이유: 각 질문이 이전 답변을 기반으로 합니다. 집중적이고 점진적입니다.
</Good>

<Bad>
직접 찾아볼 수 있는 것을 묻기:
```
Planner: "Where is authentication implemented in your codebase?"
User: "Uh, somewhere in src/auth I think?"
```
나쁜 이유: planner는 사용자에게 묻기 전에 explore 에이전트를 띄워 알아봐야 합니다.
</Bad>

<Bad>
여러 질문을 한꺼번에 묶기:
```
"What's the scope? And the timeline? And who's the audience?"
```
나쁜 이유: 세 가지 질문을 한 번에 던지면 답변이 피상적이 됩니다. 질문은 하나씩 하세요.
</Bad>

<Advanced>
## 디자인 옵션 제시

인터뷰 중 디자인 선택지를 제시할 때는 다음처럼 나눠서 보여줍니다:

1. **개요** (2-3문장)
2. **Option A**와 trade-off
3. [사용자 반응 대기]
4. **Option B**와 trade-off
5. [사용자 반응 대기]
6. **Recommendation** (옵션들을 논의한 뒤에만)

각 옵션의 형식:

```
### Option A: [Name]
**Approach:** [1 sentence]
**Pros:** [bullets]
**Cons:** [bullets]

What's your reaction to this approach?
```

## 질문 분류

인터뷰 질문을 하기 전에 먼저 분류합니다:

| 유형 | 예시 | 동작 |
| --------------- | ------------------------------------- | ------------------------------ |
| 코드베이스 사실 | "What patterns exist?", "Where is X?" | 먼저 탐색하고, 사용자에게 묻지 않음 |
| 사용자 선호 | "Priority?", "Timeline?"              | `AskUserQuestion`으로 사용자에게 묻기 |
| 범위 결정 | "Include feature Y?"                  | 사용자에게 묻기 |
| 요구사항 | "Performance constraints?"            | 사용자에게 묻기 |

## 검토 품질 기준

| 기준 | 표준 |
| ------------ | -------------------------- |
| 명확성 | 주장의 80%+가 파일/라인을 인용 |
| 테스트 가능성 | 기준의 90%+가 구체적 |
| 검증 | 모든 파일 참조가 실제로 존재 |
| 구체성 | 모호한 용어 없음 |

## 폐기 공지

별도의 `/planner`, `/ralplan`, `/review` 스킬은 `/plan`으로 통합되었습니다. 모든 워크플로(인터뷰, 직접, 합의, 검토)는 `/plan`을 통해 사용할 수 있습니다.
</Advanced>

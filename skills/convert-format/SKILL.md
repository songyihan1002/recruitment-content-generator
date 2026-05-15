---
name: convert-format
type: orchestrator
description: 기존 채용 콘텐츠를 다른 채널 형식으로 변환하는 지휘자
---

# Convert-Format Skill

## 목표

기존 채용 콘텐츠를 입력받아 writer 에이전트의 `channel-convert` 서브롤과
reviewer 에이전트를 순차적으로 지휘하여 채널 변환 초안과 검수 결과를 산출함.

## 참조

반드시 아래 두 공유 리소스를 먼저 로드할 것:
- `resources/guides/combine-prompt.md` — 에이전트 프롬프트 조립 방법
- `resources/guides/call-subagent.md` — 런타임별 서브에이전트 호출 방법

## 입력

```
원본 콘텐츠: {기존 채용 콘텐츠 텍스트 붙여넣기}
변환 대상 채널: {예: 인스타그램}
```

## 워크플로우

### STEP 1. 입력 검증

- `원본 콘텐츠`, `변환 대상 채널` 2개 항목 모두 입력됐는지 확인
- 누락 항목이 있으면 사용자에게 질문 후 재확인
- 변환 대상 채널이 지원 목록(채용공고/SNS/블로그/사내공지)에 있는지 확인

### STEP 2. writer 에이전트 호출 (channel-convert 서브롤)

`resources/guides/combine-prompt.md`에 따라 프롬프트를 조립하고,
`resources/guides/call-subagent.md`에 따라 writer 에이전트를 호출:

- **에이전트**: `recruitment-content-generator:writer:writer`
- **서브롤**: `channel-convert`
- **전달 컨텍스트**: 원본 콘텐츠 전체, 변환 대상 채널
- **기대 출력**: 변환된 채용 콘텐츠 초안

### STEP 3. reviewer 에이전트 호출

`resources/guides/combine-prompt.md`에 따라 프롬프트를 조립하고,
`resources/guides/call-subagent.md`에 따라 reviewer 에이전트를 호출:

- **에이전트**: `recruitment-content-generator:reviewer:reviewer`
- **전달 컨텍스트**: writer 변환 초안, 변환 대상 채널
- **기대 출력**: 검수 결과 (체크리스트 + 판정)

### STEP 4. 최종 결과 취합·출력

```markdown
# 채널 변환 결과

## 변환 정보
- **변환 대상 채널**: {채널}

---

{writer 변환 초안}

---

{reviewer 검수 결과}
```

reviewer 판정이 ❌ 반려인 경우:
> "수정이 필요합니다. writer에게 재작성을 요청합니다."  
> → STEP 2로 돌아가 reviewer 수정 의견을 포함하여 writer 재호출 (최대 1회)

## 에이전트 호출 규칙

본 스킬은 위임형(Orchestrator) 스킬로, 아래 규칙을 런타임과 무관하게 강제 적용함.

### 에이전트 FQN 목록

| 순서 | FQN | 역할 |
|------|-----|------|
| 1 | `recruitment-content-generator:writer:writer` | 채널 변환 초안 작성 (channel-convert 서브롤) |
| 2 | `recruitment-content-generator:reviewer:reviewer` | 변환 초안 품질 검수 |

### 프롬프트 조립 절차

1. `resources/guides/combine-prompt.md`를 로드하여 프롬프트 조립 방법 확인
2. 에이전트별 SSOT(`agents/{name}/AGENT.md`, `agentcard.yaml`, `tools.yaml`) 내용을 합성
3. `gateway/runtime-mapping.yaml`에서 MEDIUM 티어 모델(`claude-sonnet-4-6`) 확인
4. writer 호출 시 서브롤 `channel-convert` 명시
5. persona(별명, 역할) 삽입하여 최종 프롬프트 완성

### 모델·도구·금지액션 구체화 규칙

- **모델**: `gateway/runtime-mapping.yaml`의 `tier_mapping.claude-code.MEDIUM` → `claude-sonnet-4-6`
- **writer 허용 도구**: Read (빌트인)
- **reviewer 허용 도구**: Read (빌트인)
- **금지액션**: `file_delete` (모든 에이전트 공통)

### 런타임별 호출 방법

`resources/guides/call-subagent.md`를 참조하여 현재 AI_RUNTIME에 맞는 호출 방식 적용:
- Claude Code: `Agent` 도구 사용, `subagent_type` = FQN
- Cursor: cursor/task 방식
- Antigravity/Codex: spawn_agent 방식

---

## 검증

- writer, reviewer 2개 에이전트를 모두 호출했는지 확인
- writer에 channel-convert 서브롤이 명시됐는지 확인
- 최종 출력에 변환 초안과 검수 결과가 모두 포함됐는지 확인

---
name: generate-content
type: orchestrator
description: 채용 콘텐츠 초안 생성 지휘자 — researcher → writer → reviewer 순차 실행
---

# Generate-Content Skill

## 목표

직무명·타겟·채널을 입력받아 researcher → writer → reviewer 에이전트를 순차적으로 지휘하여
이수 톤앤매너 기반 채용 콘텐츠 초안과 검수 결과를 산출함.

## 참조

반드시 아래 두 공유 리소스를 먼저 로드할 것:
- `resources/guides/combine-prompt.md` — 에이전트 프롬프트 조립 방법
- `resources/guides/call-subagent.md` — 런타임별 서브에이전트 호출 방법

## 입력

```
직무명: {예: 화학공정 엔지니어}
타겟: {예: 경력 3~5년 이공계 전공자}
채널: {예: 인스타그램}
```

## 워크플로우

### STEP 1. 입력 검증

- `직무명`, `타겟`, `채널` 3개 항목 모두 입력됐는지 확인
- 누락 항목이 있으면 사용자에게 질문 후 재확인
- 채널 값이 지원 목록(채용공고/SNS/블로그/사내공지)에 있는지 확인

### STEP 2. researcher 에이전트 호출

`resources/guides/combine-prompt.md`에 따라 프롬프트를 조립하고,
`resources/guides/call-subagent.md`에 따라 researcher 에이전트를 호출:

- **에이전트**: `recruitment-content-generator:researcher:researcher`
- **전달 컨텍스트**: 직무명, 채널
- **기대 출력**: 레퍼런스 서칭 결과 (markdown 표 + 인사이트 요약)

WebSearch 실패 또는 결과 없을 시 researcher의 "레퍼런스 없음" 메시지를 그대로 수용하고 STEP 3으로 진행.

### STEP 3. writer 에이전트 호출

`resources/guides/combine-prompt.md`에 따라 프롬프트를 조립하고,
`resources/guides/call-subagent.md`에 따라 writer 에이전트를 호출:

- **에이전트**: `recruitment-content-generator:writer:writer`
- **전달 컨텍스트**: 직무명, 타겟, 채널, researcher 결과 전체
- **기대 출력**: 채용 콘텐츠 초안

### STEP 4. reviewer 에이전트 호출

`resources/guides/combine-prompt.md`에 따라 프롬프트를 조립하고,
`resources/guides/call-subagent.md`에 따라 reviewer 에이전트를 호출:

- **에이전트**: `recruitment-content-generator:reviewer:reviewer`
- **전달 컨텍스트**: writer 초안 전체, 직무명, 채널
- **기대 출력**: 검수 결과 (체크리스트 + 판정)

### STEP 5. 최종 결과 취합·출력

```markdown
# 채용 콘텐츠 생성 결과

## 입력 정보
- **직무**: {직무명}
- **타겟**: {타겟}
- **채널**: {채널}

---

{researcher 레퍼런스 서칭 결과}

---

{writer 채용 콘텐츠 초안}

---

{reviewer 검수 결과}
```

reviewer 판정이 ❌ 반려인 경우:
> "수정이 필요합니다. writer에게 재작성을 요청합니다."  
> → STEP 3으로 돌아가 reviewer 수정 의견을 포함하여 writer 재호출 (최대 1회)

## 에이전트 호출 규칙

본 스킬은 위임형(Orchestrator) 스킬로, 아래 규칙을 런타임과 무관하게 강제 적용함.

### 에이전트 FQN 목록

| 순서 | FQN | 역할 |
|------|-----|------|
| 1 | `recruitment-content-generator:researcher:researcher` | 경쟁사 콘텐츠 수집·요약 |
| 2 | `recruitment-content-generator:writer:writer` | 채용 콘텐츠 초안 작성 |
| 3 | `recruitment-content-generator:reviewer:reviewer` | 초안 품질 검수 |

### 프롬프트 조립 절차

1. `resources/guides/combine-prompt.md`를 로드하여 프롬프트 조립 방법 확인
2. 에이전트별 SSOT(`agents/{name}/AGENT.md`, `agentcard.yaml`, `tools.yaml`) 내용을 합성
3. `gateway/runtime-mapping.yaml`에서 MEDIUM 티어 모델(`claude-sonnet-4-6`) 확인
4. persona(별명, 역할) 삽입하여 최종 프롬프트 완성

### 모델·도구·금지액션 구체화 규칙

- **모델**: `gateway/runtime-mapping.yaml`의 `tier_mapping.claude-code.MEDIUM` → `claude-sonnet-4-6`
- **researcher 허용 도구**: WebSearch (빌트인)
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

- researcher, writer, reviewer 3개 에이전트를 모두 호출했는지 확인
- 최종 출력에 3개 에이전트 결과가 모두 포함됐는지 확인
- combine-prompt.md와 call-subagent.md를 참조했는지 확인

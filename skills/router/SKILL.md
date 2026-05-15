---
name: router
type: router
description: 사용자 의도에 따라 generate-content 또는 convert-format 스킬로 분기
---

# Router Skill

## 목표

사용자 입력을 분석하여 `generate-content` 또는 `convert-format` 스킬 중 적절한 스킬로 라우팅함.

## 워크플로우

### STEP 1. 사용자 입력 분석

입력에서 아래 신호를 탐지:

| 신호 | 라우팅 대상 |
|------|------------|
| "원본 콘텐츠", "변환", "다른 채널로", "포맷 변경" 포함 | → convert-format |
| "직무명", "타겟", "새로 만들어", "생성" 포함 또는 직무명만 입력 | → generate-content |
| 신호 불명확 | → STEP 2 |

### STEP 2. 의도 확인 (신호 불명확 시)

아래 질문으로 사용자 의도 확인:

> 어떤 작업을 원하시나요?
>
> 1. **새 채용 콘텐츠 초안 생성** — 직무·타겟·채널을 입력하면 초안을 만들어 드립니다
> 2. **기존 콘텐츠 채널 변환** — 기존 채용 콘텐츠를 다른 채널 형식으로 변환합니다

### STEP 3. 라우팅 실행

판단 결과에 따라:
- `generate-content` → `resources/guides/combine-prompt.md`와 `resources/guides/call-subagent.md`를 참조하여 generate-content 스킬 호출
- `convert-format` → `resources/guides/combine-prompt.md`와 `resources/guides/call-subagent.md`를 참조하여 convert-format 스킬 호출

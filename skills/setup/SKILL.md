---
name: setup
type: setup
description: 채용 콘텐츠 생성기 초기 세팅 가이드
---

# Setup Skill

## 목표

플러그인 최초 사용 전 필요한 세팅 사항을 안내하고 준비 상태를 점검함.

## 워크플로우

### STEP 1. 톤앤매너 가이드 파일 확인

`resources/guides/tone-and-manner.md` 파일이 존재하는지 확인:

- **존재함**: "✅ 톤앤매너 가이드 확인 완료" 출력 후 STEP 2 진행
- **존재하지 않음**: 아래 안내 출력 후 **중단**

  > ⚠️ 톤앤매너 가이드가 없습니다.
  >
  > **생성 경로**: `resources/guides/tone-and-manner.md`
  >
  > 파일에 포함할 내용:
  > - 이수 브랜드 어조 및 보이스 원칙
  > - 채널별 작성 가이드 (채용공고 / SNS / 블로그 / 사내공지)
  > - 권장 표현·금지어 목록
  > - 채널별 분량 기준
  >
  > 파일 생성 후 다시 `/recruitment-content-generator:setup`을 실행하세요.

### STEP 2. 세팅 완료 안내

```
✅ 채용 콘텐츠 생성기 세팅 완료

사용 가능한 명령어:
  /recruitment-content-generator:generate-content  — 채용 콘텐츠 초안 생성
  /recruitment-content-generator:convert-format    — 채널 형식 변환
  /recruitment-content-generator:help              — 사용법 안내

바로 시작하려면:
  /recruitment-content-generator:generate-content
```

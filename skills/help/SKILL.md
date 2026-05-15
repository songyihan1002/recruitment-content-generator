---
name: help
type: help
description: 채용 콘텐츠 생성기 사용법 안내
---

# Help Skill

## 목표

플러그인의 기능, 입력 형식, 출력 결과, 사용 팁을 안내함.

## 워크플로우

사용자에게 아래 내용을 출력:

---

## 채용 콘텐츠 생성기 사용법

### 기능 개요

이수 톤앤매너 가이드를 기반으로 채용 콘텐츠 초안을 자동으로 생성합니다.  
경쟁사 콘텐츠 리서치 → 초안 작성 → 품질 검수 과정을 자동화합니다.

---

### 명령어 목록

| 명령어 | 설명 |
|--------|------|
| `/recruitment-content-generator:generate-content` | 채용 콘텐츠 초안 생성 (메인 플로우) |
| `/recruitment-content-generator:convert-format` | 기존 콘텐츠를 다른 채널 형식으로 변환 |
| `/recruitment-content-generator:setup` | 초기 세팅 상태 점검 |
| `/recruitment-content-generator:help` | 이 도움말 보기 |

---

### generate-content 입력 형식

```
직무명: {예: 화학공정 엔지니어}
타겟: {예: 경력 3~5년 이공계}
채널: {예: 인스타그램 / 채용공고 / 블로그 / 사내공지}
```

**지원 채널**:
- `채용공고` — 잡코리아·사람인·LinkedIn 게재용 (600~900자)
- `인스타그램 / SNS` — 인스타그램 채용 포스팅 (150~300자 + 해시태그)
- `블로그` — 네이버 블로그·브런치 원고 (800~1,200자)
- `사내공지` — 슬랙·사내게시판 공지 (200~400자)

---

### convert-format 입력 형식

```
원본 콘텐츠: {기존 채용 콘텐츠 붙여넣기}
변환 대상 채널: {예: 채용공고 → 인스타그램}
```

---

### 출력 결과

1. **레퍼런스 서칭 결과** (researcher) — 경쟁사 콘텐츠 3~5건 요약
2. **채용 콘텐츠 초안** (writer) — 채널별 최적화 초안
3. **검수 결과** (reviewer) — 체크리스트 + 승인/수정 의견

---

### 사전 요건

`resources/guides/tone-and-manner.md` 파일이 있어야 합니다.  
없으면 `/recruitment-content-generator:setup`으로 점검하세요.

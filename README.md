# recruitment-content-generator

이수 톤앤매너 기반 채용 콘텐츠 초안 자동 생성 Claude Code 플러그인.

직무·타겟·채널을 입력하면 경쟁사 리서치 → 초안 작성 → 품질 검수를 자동으로 수행합니다.

---

## 설치 요건

- Claude Code CLI 설치
- `resources/guides/tone-and-manner.md` 파일 준비 (이수 내부 작성 필요)

---

## 시작하기

### 1. 세팅 점검

```
/recruitment-content-generator:setup
```

톤앤매너 가이드 파일 존재 여부를 확인하고 안내합니다.

### 2. 채용 콘텐츠 생성

```
/recruitment-content-generator:generate-content

직무명: 화학공정 엔지니어
타겟: 경력 3~5년 이공계 전공자
채널: 채용공고
```

### 3. 채널 변환

```
/recruitment-content-generator:convert-format

원본 콘텐츠: [기존 채용 공고 텍스트]
변환 대상 채널: 인스타그램
```

---

## 지원 채널

| 채널 | 분량 | 설명 |
|------|------|------|
| 채용공고 | 600~900자 | 잡코리아·사람인·LinkedIn |
| 인스타그램/SNS | 150~300자 + 해시태그 | 인스타그램 채용 포스팅 |
| 블로그 | 800~1,200자 | 네이버 블로그·브런치 |
| 사내공지 | 200~400자 | 슬랙·사내게시판 |

---

## 명령어 목록

| 명령어 | 설명 |
|--------|------|
| `/recruitment-content-generator` | 의도 파악 후 자동 라우팅 |
| `/recruitment-content-generator:generate-content` | 채용 콘텐츠 초안 생성 |
| `/recruitment-content-generator:convert-format` | 채널 형식 변환 |
| `/recruitment-content-generator:setup` | 초기 세팅 점검 |
| `/recruitment-content-generator:help` | 사용법 안내 |

---

## 에이전트 구성

| 에이전트 | 역할 | 모델 |
|----------|------|------|
| researcher | 경쟁사 채용 콘텐츠 수집·요약 | claude-sonnet-4-6 |
| writer | 채널별 콘텐츠 초안 작성 | claude-sonnet-4-6 |
| reviewer | 톤앤매너 기준 품질 검수 | claude-sonnet-4-6 |

---

## 프로젝트 구조

```
rc/
├── agents/
│   ├── researcher/     # AGENT.md, agentcard.yaml, tools.yaml
│   ├── writer/         # AGENT.md, agentcard.yaml, tools.yaml
│   └── reviewer/       # AGENT.md, agentcard.yaml, tools.yaml
├── skills/
│   ├── setup/          # SKILL.md
│   ├── help/           # SKILL.md
│   ├── router/         # SKILL.md
│   ├── generate-content/ # SKILL.md
│   └── convert-format/ # SKILL.md
├── commands/           # 슬래시 커맨드 진입점 5개
├── gateway/            # install.yaml, runtime-mapping.yaml
├── resources/
│   └── guides/         # tone-and-manner.md (별도 작성 필요)
└── .claude/agents/     # 런타임 어댑터 (Claude Code)
```

---

## 주의사항

- `resources/guides/tone-and-manner.md`가 없으면 콘텐츠 생성이 중단됩니다.
- WebSearch 실패 시 리서처 결과 없이 초안 작성을 계속 진행합니다.
- 작성자: songyi | 버전: 0.0.1

# 개발 계획서

## 기본 정보
- 플러그인명: recruitment-content-generator
- 목표: 직무·타겟·채널을 입력하면 이수 톤앤매너 기반 채용 콘텐츠 초안을 자동으로 생성하여 반복 작성 소모 시간(약 4~6시간/주)을 절감
- 대상 도메인: 채용/HR, 콘텐츠 제작
- 대상 사용자: 기업문화 채용 담당자 (이수 HR 인턴)

---

## 핵심기능

- 레퍼런스 서칭:  
  WebSearch MCP(빌트인)로 경쟁사 채용 콘텐츠를 자동 수집·요약.  
  검색 실패 시 사용자에게 알림 후 초안 생성 단계로 진행.

- 초안 생성:  
  `resources/guides/tone-and-manner.md`를 시스템 프롬프트로 로드하여  
  직무·타겟·채널·키워드·분량 기반으로 채용 콘텐츠 초안 생성.  
  가이드 파일 미존재 시 안내 메시지 출력 후 중단.

- 브랜드 체크:  
  이수 브랜드 가이드라인 체크리스트를 자동 점검하고  
  항목별 OK/NG + 수정 제안을 피드백 리스트로 출력.

- 채널 포맷 변환:  
  기작성 원고를 타겟 채널(인스타그램·링크드인·블로그·사내공지)의  
  글자수·해시태그·어조 규칙에 맞춰 자동 변환.

---

## 업무 플로우

### 콘텐츠 초안 생성
- Step 1. 파라미터 입력:  
  직무명·타겟·채널·핵심 키워드·분량을 수집. AskUserQuestion으로 확인.
- Step 2. 레퍼런스 서칭:  
  researcher 에이전트가 WebSearch로 경쟁사 채용 콘텐츠 3~5건 수집·요약.
- Step 3. 초안 생성:  
  writer 에이전트가 톤앤매너 가이드 로드 후 채널별 초안 출력.
- Step 4. 브랜드 체크:  
  reviewer 에이전트가 가이드라인 체크리스트 점검 후 피드백 리스트 출력.
- Step 5. 수정 반영:  
  사용자 피드백 입력 시 Step 3으로 복귀 (writer 에이전트 재호출).

### 채널 포맷 변환
- Step 1. 원문 입력:  
  기작성 원고 또는 생성된 초안 입력.
- Step 2. 채널 선택:  
  변환 대상 채널 선택 (인스타그램 / 링크드인 / 블로그 / 사내공지).
- Step 3. 변환 출력:  
  writer 에이전트(sub_role=channel-convert)가 채널별 포맷으로 변환 후 출력.

---

## 기술 요구사항

### 기술 스택
- 런타임: Claude Code (AI_RUNTIME)
- 언어/라이브러리: 없음 (커스텀 도구 불필요)
- 외부 도구: WebSearch (Claude Code 빌트인)

### 파일 의존성
| 파일 | 경로 | 현황 |
|------|------|------|
| 톤앤매너 가이드 | `resources/guides/tone-and-manner.md` | 인턴십 중 작성 예정 |
| 브랜드 체크리스트 | `tone-and-manner.md` 내 섹션으로 포함 | 인턴십 중 작성 예정 |

### 에러 처리 방침
- 톤앤매너 가이드 미존재: 안내 메시지 출력 후 중단
- WebSearch 실패: 레퍼런스 서칭 건너뛰고 초안 생성 진행 (사용자 알림)
- 글자수 초과: 자동 요약 후 재출력

---

## 공유자원

| 자원 유형 | 자원명 | 자원 경로 |
|----------|--------|-----------|
| 가이드 | combine-prompt | C:\Users\한송이\plugins\dmap\resources\guides\combine-prompt.md |
| 가이드 | call-subagent | C:\Users\한송이\plugins\dmap\resources\guides\call-subagent.md |
| 템플릿 | develop | C:\Users\한송이\plugins\dmap\resources\templates\general\develop.md |
| 템플릿 | README-plugin-template | C:\Users\한송이\plugins\dmap\resources\templates\plugin\README-plugin-template.md |
| 샘플 | README | C:\Users\한송이\plugins\dmap\resources\samples\plugin\README.md |

### 커스텀 도구 개발 계획
없음 — WebSearch(빌트인), Read(빌트인)만 사용하므로 커스텀 도구 불필요.

---

## 플러그인 구조 설계

---

### 에이전트 구성 설계

#### 에이전트 목록 및 역할

| 에이전트 | 티어 | 역할 | 책임 |
|---------|------|------|------|
| researcher | MEDIUM | 콘텐츠 리서처 | 경쟁사 채용 콘텐츠 WebSearch 수집·요약 |
| writer | MEDIUM | 콘텐츠 작성가 | 이수 톤앤매너 기반 채용 콘텐츠 초안 생성 및 채널 포맷 변환 (5개 세부역할) |
| reviewer | MEDIUM | 브랜드 검토자 | 이수 브랜드 가이드라인 체크리스트 점검 및 피드백 리스트 생성 |

**writer 세부역할 (sub_roles):**

| 세부역할 | kebab-case | 설명 |
|---------|-----------|------|
| 채용공고 | job-posting | 직무소개·담당업무·자격요건·우대사항·복리후생 구조 초안 |
| SNS콘텐츠 | sns-content | 인스타그램/링크드인 포스팅 본문 + 해시태그 |
| 블로그 | blog | 서론-본론-결론 장문 원고 |
| 사내공지 | internal-notice | 대상·내용·일정·문의처 포함 공지 형식 |
| 채널변환 | channel-convert | 원문을 채널별 글자수·해시태그 포맷으로 변환 |

#### 에이전트 간 의존성

```
generate-content 스킬
  → researcher (레퍼런스 서칭)
  → writer (초안 생성 / job-posting·sns-content·blog·internal-notice)
  → reviewer (브랜드 체크)

convert-format 스킬
  → writer (채널 변환 / channel-convert)
```

---

#### 스킬 목록

| 스킬명 | 유형 | 필수 | 설명 | 워크플로우 |
|--------|------|:----:|------|----------|
| setup | Setup | 필수 | 플러그인 초기 설정 (환경변수, 가이드 파일 경로 안내) | Phase 0~2 |
| help | Help | 권장 | 사용 안내 즉시 출력 | — |
| router | Router | 필수 | 요청 의도 판별 후 스킬 라우팅 | generate-content / convert-format |
| generate-content | Orchestrator | 필수 | 콘텐츠 초안 생성 메인 워크플로우 | Phase 0~4 |
| convert-format | Orchestrator | 필수 | 채널 포맷 변환 워크플로우 | Phase 0~2 |

> 지휘자스킬이 2개(generate-content, convert-format)이므로 router 스킬 필수 생성.

#### 스킬 워크플로우

**generate-content (Orchestrator)**
- Phase 0: 파라미터 입력 수집 (직접 수행)
- Phase 1: 레퍼런스 서칭 → Agent: researcher
- Phase 2: 초안 생성 → Agent: writer (sub_role = 채널에 맞는 세부역할)
- Phase 3: 브랜드 체크 → Agent: reviewer
- Phase 4: 결과 출력 및 수정 반영 반복 (직접 수행)

**convert-format (Orchestrator)**
- Phase 0: 원문 및 채널 입력 수집 (직접 수행)
- Phase 1: 채널 변환 → Agent: writer (sub_role=channel-convert)
- Phase 2: 결과 출력 (직접 수행)

**router (Router)**
- "채용공고 만들어", "초안 생성" 등 → generate-content 스킬
- "포맷 변환", "채널 변환" 등 → convert-format 스킬

---

### Gateway 설정 설계

#### install.yaml (설치 매니페스트)

외부 도구 없음 (WebSearch, Read 모두 Claude Code 빌트인).  
MCP 서버·LSP 서버·커스텀 도구 불필요.

```yaml
# WebSearch, Read는 Claude Code 빌트인 — 별도 설치 불필요
# 등록할 외부 도구 없음
mcp_servers: []
lsp_servers: []
custom_tools: []
```

#### runtime-mapping.yaml (추상 → 구체 매핑)

```yaml
tier_mapping:
  default:
    claude-code:
      HEAVY: {model: "claude-opus-4-7"}
      HIGH:  {model: "claude-opus-4-7"}
      MEDIUM: {model: "claude-sonnet-4-6"}
      LOW:   {model: "claude-haiku-4-5"}
    cursor:
      HEAVY: {model: "claude-opus-4-7"}
      HIGH:  {model: "claude-opus-4-7"}
      MEDIUM: {model: "claude-sonnet-4-6"}
      LOW:   {model: "claude-haiku-4-5"}
    codex:
      HEAVY: {model: "gpt-5.4"}
      HIGH:  {model: "gpt-5.4"}
      MEDIUM: {model: "gpt-5.4"}
      LOW:   {model: "gpt-5.4-mini"}
    antigravity:
      HEAVY: {model: "claude-opus-4-7"}
      HIGH:  {model: "claude-opus-4-7"}
      MEDIUM: {model: "claude-sonnet-4-6"}
      LOW:   {model: "claude-haiku-4-5"}

# WebSearch, Read는 빌트인 → tool_mapping 불필요
tool_mapping: {}

action_mapping:
  file_read: ["Read", "Glob"]
  file_write: ["Write", "Edit"]
  file_delete: ["Bash"]
  code_execute: ["Bash"]
  network_access: ["WebFetch", "WebSearch"]
  user_interact: ["AskUserQuestion"]
  agent_delegate: ["Agent"]
```

---

### 디렉토리 구조 설계

```
C:\Users\한송이\Workspace\rc\   (PLUGIN_DIR)
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   ├── setup/
│   │   └── SKILL.md
│   ├── help/
│   │   └── SKILL.md
│   ├── router/
│   │   └── SKILL.md
│   ├── generate-content/
│   │   └── SKILL.md
│   └── convert-format/
│       └── SKILL.md
├── agents/
│   ├── researcher/
│   │   ├── AGENT.md
│   │   ├── agentcard.yaml
│   │   └── tools.yaml
│   ├── writer/
│   │   ├── AGENT.md
│   │   ├── agentcard.yaml
│   │   └── tools.yaml
│   └── reviewer/
│       ├── AGENT.md
│       ├── agentcard.yaml
│       └── tools.yaml
├── .claude/agents/              # 런타임 어댑터 (Phase 3 Step 4-A 자동 생성)
│   ├── researcher.md
│   ├── writer.md
│   └── reviewer.md
├── .cursor/agents/
│   ├── researcher.md
│   ├── writer.md
│   └── reviewer.md
├── .codex/agents/
│   ├── researcher.toml
│   ├── writer.toml
│   └── reviewer.toml
├── .antigravity/agents/
│   ├── researcher.md
│   ├── writer.md
│   └── reviewer.md
├── gateway/
│   ├── install.yaml
│   └── runtime-mapping.yaml
├── commands/
│   ├── setup.md
│   ├── help.md
│   ├── router.md
│   ├── generate-content.md
│   └── convert-format.md
├── resources/
│   └── guides/
│       ├── combine-prompt.md        # 공유자원 복사
│       ├── call-subagent.md         # 공유자원 복사 (필수)
│       └── tone-and-manner.md       # 인턴십 중 담당자와 함께 작성 예정
├── output/                          # 기존 산출물 (팀 기획서, 요구사항 등)
│   ├── team-plan-recruitment-content-generator.md
│   ├── requirements.md
│   └── develop-plan.md
├── AGENTS.md
├── CLAUDE.md
├── .gitignore
└── README.md
```

---

## 개발 계획

### 개발 순서 (순차적)

| 순번 | 단계 | 파일/디렉토리 | 검증 방법 |
|------|------|------------|---------|
| 1 | 플러그인 스켈레톤 생성 | `.claude-plugin/`, `skills/`, `agents/`, `gateway/`, `commands/`, `.gitignore` | 디렉토리 구조 확인 |
| 2 | gateway/install.yaml | `gateway/install.yaml` | 파일 존재 확인 |
| 3 | gateway/runtime-mapping.yaml | `gateway/runtime-mapping.yaml` | tier_mapping 4 런타임 포함 확인 |
| 4 | 공유자원 복사 | `resources/guides/combine-prompt.md`, `call-subagent.md` | 파일 존재 확인 |
| 5 | researcher 에이전트 개발 | `agents/researcher/` | AGENT.md + agentcard.yaml + tools.yaml |
| 6 | writer 에이전트 개발 | `agents/writer/` | sub_roles 5개 포함 확인 |
| 7 | reviewer 에이전트 개발 | `agents/reviewer/` | AGENT.md + agentcard.yaml + tools.yaml |
| 8 | 런타임 어댑터 포인터 생성 | `.claude/`, `.cursor/`, `.codex/`, `.antigravity/` | 각 런타임별 파일 N*4개 확인 |
| 9 | setup 스킬 개발 | `skills/setup/SKILL.md` | 환경변수 셋팅 Phase 포함 확인 |
| 10 | help 스킬 개발 | `skills/help/SKILL.md` | 즉시 출력 방식 확인 |
| 11 | generate-content 스킬 개발 | `skills/generate-content/SKILL.md` | 에이전트 호출 규칙 섹션 포함 확인 |
| 12 | convert-format 스킬 개발 | `skills/convert-format/SKILL.md` | 에이전트 호출 규칙 섹션 포함 확인 |
| 13 | router 스킬 개발 | `skills/router/SKILL.md` | 라우팅 규칙 확인 |
| 14 | commands/ 진입점 생성 | `commands/*.md` | 5개 파일 확인 |
| 15 | plugin.json / marketplace.json | `.claude-plugin/` | 필수 필드 확인 |
| 16 | AGENTS.md 최종 업데이트 | `AGENTS.md` | 팀 소개, 멤버, 스킬 약어 포함 확인 |
| 17 | CLAUDE.md 생성 | `CLAUDE.md` | @AGENTS.md 포함 확인 |
| 18 | README.md 작성 | `README.md` | 6개 필수 섹션 포함 확인 |
| 19 | Phase 5 전체 검증 | 전체 | SKILL.md 검증 체크리스트 통과 |

### 병렬 가능 단계
- 순번 5·6·7 (에이전트 3개 개발) 병렬 가능
- 순번 9·10 (setup·help 스킬) 병렬 가능
- 순번 11·12·13 (orchestrator·router 스킬) 일부 병렬 가능
- 순번 15·16·17 병렬 가능

### 공유 자원 활용 계획
| 자원명 | 복사 위치 | 활용 단계 |
|--------|---------|---------|
| combine-prompt | `resources/guides/combine-prompt.md` | 스킬 개발 시 프롬프트 조립 참조 |
| call-subagent | `resources/guides/call-subagent.md` | 스킬 개발 시 서브 에이전트 호출 참조 |
| develop | Phase 3 개발 참조 | 개발 계획서 템플릿 참조 |
| README-plugin-template | README.md 작성 참조 | 순번 18 |
| README (샘플) | README.md 참조용 | 순번 18 |

### 환경 변수 (.env)
없음 — 커스텀 도구·API Key 불필요.

### 에이전트 FQN 참조

| 에이전트 | FQN |
|---------|-----|
| researcher | `recruitment-content-generator:researcher:researcher` |
| writer | `recruitment-content-generator:writer:writer` |
| reviewer | `recruitment-content-generator:reviewer:reviewer` |

@AGENTS.md

# CLAUDE.md

## 프로젝트 개요

**플러그인명**: recruitment-content-generator  
**목적**: 이수 톤앤매너 기반 채용 콘텐츠 초안 자동 생성  
**작성자**: songyi  
**버전**: 0.0.1

---

## 핵심 규칙

1. 에이전트 호출 시 항상 `resources/guides/combine-prompt.md`와 `resources/guides/call-subagent.md`를 참조한다.
2. `resources/guides/tone-and-manner.md`가 없으면 콘텐츠 생성을 시작하지 않는다.
3. 에이전트 정의 수정은 `agents/{name}/` SSOT에서만 한다. 런타임 어댑터는 직접 수정하지 않는다.
4. 새 채널 추가 시 writer의 서브롤과 reviewer의 체크리스트 분량 기준을 함께 업데이트한다.

---

## 디렉토리 구조 참조

```
rc/
├── AGENTS.md              ← 팀 구성 및 행동 원칙
├── CLAUDE.md              ← 이 파일
├── README.md              ← 사용자 가이드
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── agents/
│   ├── researcher/        ← SSOT
│   ├── writer/            ← SSOT (sub_roles 5개)
│   └── reviewer/          ← SSOT
├── skills/
│   ├── setup/
│   ├── help/
│   ├── router/
│   ├── generate-content/  ← 오케스트레이터
│   └── convert-format/    ← 오케스트레이터
├── commands/              ← 슬래시 커맨드 진입점
├── gateway/
│   ├── install.yaml
│   └── runtime-mapping.yaml
├── resources/
│   └── guides/
│       ├── combine-prompt.md
│       ├── call-subagent.md
│       └── tone-and-manner.md  ← 별도 작성 필요
└── .claude/agents/        ← Claude Code 런타임 어댑터
```

---

## 모델 티어 기준

- researcher / writer / reviewer: 모두 MEDIUM → `claude-sonnet-4-6`
- 자세한 매핑: `gateway/runtime-mapping.yaml` 참조

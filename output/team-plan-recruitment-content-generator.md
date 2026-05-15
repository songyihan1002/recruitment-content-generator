# 팀 기획서

## 기본 정보
- 플러그인명: recruitment-content-generator
- 목표: 직무·타겟·채널을 입력하면 이수 톤앤매너 기반 채용 콘텐츠 초안을 자동으로 생성하여 반복 작성 소모 시간을 절감
- 대상 도메인: 채용/HR, 콘텐츠 제작
- 대상 사용자: 기업문화 채용 담당자 (이수 HR 인턴)

## 핵심기능
- 레퍼런스 서칭: 키워드 기반 경쟁사 채용 콘텐츠 자동 수집·요약
- 초안 생성: 이수 톤앤매너 가이드(시스템 프롬프트) 기반 직무·채널별 콘텐츠 초안 자동 생성
- 브랜드 체크: 브랜드 가이드라인 체크리스트 자동 점검 및 피드백 리스트 생성
- 채널 포맷 변환: 동일 원문을 채널별(SNS 글자수·해시태그) 포맷으로 자동 변환

## 사용자 플로우
### 콘텐츠 초안 생성
- Step 1. 파라미터 입력: 직무명·타겟·채널·핵심 키워드·분량을 입력
- Step 2. 레퍼런스 서칭: 경쟁사 채용 콘텐츠 자동 수집·요약 수행
- Step 3. 초안 생성: 이수 톤앤매너 기반으로 채널별 포맷 규칙을 적용한 초안 출력
- Step 4. 브랜드 체크: 브랜드 가이드라인 체크리스트 자동 점검 결과를 함께 출력
- Step 5. 수정 반영: 피드백 입력 시 재생성 (Step 3으로 반복)

### 채널 포맷 변환
- Step 1. 원문 입력: 기작성 원고 또는 생성된 초안 입력
- Step 2. 채널 선택: 변환 대상 채널 선택 (인스타그램/링크드인/블로그/사내공지 등)
- Step 3. 변환 출력: 채널별 글자수·해시태그 포맷으로 자동 변환 결과 출력

## 에이전트 구성
- researcher: 경쟁사 채용 콘텐츠 수집·요약 전문가 (MEDIUM/Sonnet)
- writer: 이수 톤앤매너 기반 채용 콘텐츠 초안 생성 전문가 (MEDIUM/Sonnet)
  - 채용공고: 직무소개·담당업무·자격요건·우대사항·복리후생 구조의 마크다운 초안 작성
  - SNS콘텐츠: 인스타그램/링크드인 포스팅 본문 + 해시태그 생성
  - 블로그: 서론-본론-결론 구조의 장문 원고 작성
  - 사내공지: 대상·내용·일정·문의처 포함 공지 형식 작성
  - 채널변환: 원문을 채널별 글자수·해시태그 포맷 기준으로 변환
- reviewer: 이수 브랜드 가이드라인 체크리스트 점검 및 피드백 리스트 생성 전문가 (MEDIUM/Sonnet)

## 공유자원
| 자원 유형 | 자원명 | 자원 경로 |
|----------|--------|------------|
| 가이드 | combine-prompt | C:\Users\한송이\plugins\dmap\resources\guides\combine-prompt.md |
| 템플릿 | develop | C:\Users\한송이\plugins\dmap\resources\templates\general\develop.md |
| 템플릿 | README-plugin-template | C:\Users\한송이\plugins\dmap\resources\templates\plugin\README-plugin-template.md |
| 샘플 | README | C:\Users\한송이\plugins\dmap\resources\samples\plugin\README.md |

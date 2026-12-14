---
title: "agnes-harness — 고객 현장 배치(FDE)용 오픈소스 에이전트 하니스: 모델·도구·승인 절차를 플러그인으로, 세션 이력·작업 상태·실행 기록을 런타임이 보관·복구, 사이드 판단 모델 Agnes Sys1과 자체 장치 프로토콜 MHS(Apache-2.0 · ★4,390 · README 스스로 pre-alpha)"
type: source
domain: ai-news
tags: [ai-news, agent-harness, fde, plugin-architecture, approval-workflow, session-recovery, agnes-sys1, mhs, self-limiting, pre-alpha]
created: 2026-12-14
updated: 2026-12-14
sources: [https://github.com/AgnesAI-Labs/agnes-harness]
reliability: medium
---

# agnes-harness — AgnesAI-Labs/agnes-harness

**URL**: https://github.com/AgnesAI-Labs/agnes-harness
**지표**: ★**4,390**(볼트 GitHub API 실측 2026-12-14 · 수집기와 정확 일치 · 당일 +149) · TypeScript · Apache-2.0 · 생성 2026-09-22 · push 2026-12-14 08:55Z(당일 활발) · 상태 배지: developer preview (pre-alpha) · Node ≥24.10 · 체크 macOS·Linux

## 핵심 인사이트
> [!insight] **"차이를 플러그인에 넣고, 하니스가 실행·기록·복구한다 — 'FDE(Forward Deployed Engineering)용'이라는 프레이밍 자체가 신규 포지셔닝"**
> README 스스로 4역할 비유: **LLM은 뇌, Agnes Sys1은 소뇌, Harness는 기억, MHS는 몸**. 판독으로 확인한 설계: (1) **승인 절차** — 명령 실행은 기본 대기, **allow once / allow for the session / deny 3단 모드**, Trace 뷰가 모델 호출·도구·승인의 타임라인을 기록("AI가 무엇을 바꿨고 누가 승인했나"를 화면 단위로 답). (2) **세션 복구** — Web·CLI·TUI·SDK가 App Server 하나를 공유하고, 세션은 플러그인 코드를 세션별로 핀 고정: 핫 업그레이드 시 새 세션은 검증된 신규 코드, 저장된 세션은 구 코드 유지, 불확실한 외부 효과는 재발송 전 조정(reconciliation) 요구. `/resume <id>`로 웹에서 시작한 세션을 터미널에서 이어받기(이력·도구 기록·결과 그대로). (3) 기본 에이전트 루프조차 플러그인 `@agnes/loop-default` — 코어가 durable facts·인가·복구를 소유. (4) **Agnes Sys1** = 구조화된 판단 질문용 사이드 모델(세션 제목 적합성 검사, "약속한 단계를 실행하기 전에 회답이 끝났는지" 검사 등) — [[System-One-모델]] 프레이밍과 정확히 겹치는 네이밍. (5) **MHS(Model Hardware Standard)** 는 MCP와 독립적인 자체 장치 프로토콜(AgnesHub 접속, 상태·도구·데이터소스 등록, 관측 스트림은 MOS) — 이번 릴리스에서 공식 플러그인화, 통합은 진행 중.

> [!warning] pre-alpha 자인 + "플러그인 샌드박스 아님" 자인 + 벤치 수치는 README 인용
> README 배지·본문이 **developer preview (pre-alpha)** 를 명시하고, 이전 버전에서의 업그레이드는 **데이터 마이그레이션 없음**(백업 후 새로 시작)이라 명시. 🎯 [[자기제한-명시]] 후보 — "What AGH is, and what it is not" 4항목 자인: **호스티드 서비스 아님**(소스 빌드 후 자체 환경 실행) · **임의 플러그인 코드의 샌드박스 아님**(일반 백엔드 플러그인은 신뢰된 in-process 코드로 실행 — 승인·커맨드 샌드박스는 지원 실행 경로에만 적용) · **인증된 장치 드라이버 아님**(MHS는 MCP와 독립) · **완성품 아님**(API·설정·플러그인 인터페이스 변동 예정). 벤치: README 인용 **ALE(Agents' Last Exam) 리더보드**에서 Agnes Harness + Agnes 2.5 Pro Beta가 overall pass rate 21.7%·overall score 42.7 — 리더보드 운영 주체의 독립성은 미확인이고 README 자체도 "결과는 모델 버전·설정·도구 구성에 좌우" 단서를 붙임.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★4,390·당일 +149 — 볼트 API 실측이 수집기 카드와 정확히 일치. README 직접 판독 완료. 생성 2026-09-22로 약 2.5개월 만에 ★4,390 + 당일 +149의 속도. 단 pre-alpha 자인 + 자체 벤치 인용 → 수치 인용 시 "README 자인" 병기 필수.
- **즉시 활용**: **낮음** — 호스티드판 없음, 소스 빌드(mise·pnpm 10.34.5·Node 24.10+) 필요, 데이터 마이그레이션 없는 신규 릴리스. 볼트가 지금 도입할 이유는 없다. 다만 approval·sessions·security 설계 문서 구성은 하니스 비교 축의 참고 자료로 즉시 가치.
- **6개월 영향력**: "FDE용 하니스"는 기업 납품형 에이전트(고객사별 차이를 플러그인으로, 승인 절차·추적·세션별 코드 고정을 제품 조건으로)를 오픈소스로 표준화하려는 시도 — 개인 워크플로우 하니스와는 다른 카테고리 선점. 관전 포인트 2개: MHS가 MCP 생태계와 충돌·수렴하는지(README 스스로 "통합 진행 중"), 에이전트가 스스로 만든 플러그인에 사람이 candidate review로 승인하는 워크플로우가 기업 도입 표준으로 자리잡는지.
- **대체 관계**: 볼트 보유 [[pi-agent-harness]]·[[hermes-agent]]·[[superpowers]]와 같은 "하니스" 단어를 쓰지만 무게중심이 다르다 — 위 3개는 개인 워크플로우·스킬 확장 축, AGH는 고객 환경 납품 축(세션별 기능 분리 "지원 에이전트의 도구가 무관한 세션에 나오지 않음", 플러그인 설치 전 버전·소스·무결성 다이제스트·기능·라이선스 표시). Claude Code와도 대체 관계가 아니라 병렬 — AGH의 목표물은 "승인 흐름·추적·복구까지 포함한 배포물"이다.
- **허와 실**: **실** — 승인 3단 모드, Trace 타임라인, 세션별 플러그인 핀 고정, Web↔터미널 `/resume`, 플러그인 무결성 다이제스트가 스크린샷·examples 디렉토리와 함께 구체적으로 서술됨. **허** — "Built for trust" 슬로건 대비 "플러그인은 신뢰된 in-process 코드"(≠샌드박스)라는 예외 자인, MHS는 "통합 진행 중", ALE 수치는 README 인용이며 리더보드 독립성 미확인.
- **액션**: (1) [[자기제한-명시]] 후보로 기록 완료 (2) 향후 하니스 관련 소스 유입 시 approval/sessions 문서를 [[pi-agent-harness]]·[[hermes-agent]] 비교 인용으로 검토 (3) ALE 수치 재인용 금지 — 리더보드 운영 주체 확인 전까지.

## 관련 페이지
- [[AgnesAI-Labs]] — 제작 조직
- [[System-One-모델]] — Agnes Sys1 판단 모델의 네이밍·프레이밍이 겹치는 축
- [[pi-agent-harness]] — 볼트 보유 하니스 비교 축(개인 워크플로우 vs FDE 납품)
- [[hermes-agent]] — 볼트 보유 하니스 비교 축
- [[superpowers]] — 볼트 보유 하니스·스킬 확장 비교 축
- [[AI-에이전트-프레임워크]] — 소속 개념 축
- [[자기제한-명시]] — "샌드박스 아님·완성품 아님" 등 4항목 자인(후보 기록)
- [[ai-news]] — 소속 도메인

## 원본
- 출처: https://github.com/AgnesAI-Labs/agnes-harness
- 검증: 볼트 GitHub API 실측 2026-12-14 — **★4,390 · TypeScript · Apache-2.0 · 생성 2026-09-22 · push 2026-12-14 08:55Z**(수집기 값과 정확 일치 · 당일 +149) · 볼트 README 판독 2026-12-14 — 승인 3단 모드·Trace·세션 핀 고정·`/resume`·MHS 상태·ALE 수치는 README 인용
- 신뢰도: ⭐⭐ (README 직접 판독 완료 · pre-alpha 자인 · ALE 수치는 README 인용·리더보드 독립성 미확인 · ★4,390 · 당일 +149)
- 한계: ALE 리더보드의 운영 주체·평가 방법 미확인 — "완전 에이전트 시스템(모델+하니스+도구)" 평가라 모델 기여와 하니스 기여의 분리 불가 · MHS·MOS의 실제 구현 상태는 README 서술만으로 확인 불가 · docs/ 내부 문서(security.md·sessions.md 등)는 이번 판독 범위 밖

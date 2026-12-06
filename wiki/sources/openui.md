---
title: openui — LLM이 UI를 스트리밍 생성하는 전용 언어(OpenUI Lang) + React/Vue/Svelte/Angular 렌더러
type: source
domain: ai-news
tags: [ai-news, github-trending, generative-ui, dsl, streaming, tool]
created: 2026-12-06
updated: 2026-12-06
sources: [https://github.com/thesysdev/openui]
reliability: medium
---

# openui — ★18,581

**URL**: https://github.com/thesysdev/openui
**지표**: ★18,581(12-06 볼트 API 실측 · 수집기 12-05 17,547 — 하루 **+1,034** · 수집기 관측 +231/일 대비 가속) · MIT · TypeScript · 생성 2024-12-02 · 최근 릴리스 @openuidev/react-lang 1.2.1 · lang-core 1.2.1(2026-12-04)

## 핵심 인사이트
> [!insight] **모델 출력을 텍스트가 아니라 "압축된 UI 기술 언어"로 받는다**
> 개발자가 허용한 컴포넌트 라이브러리에서 시스템 프롬프트를 자동 생성 → 모델이 OpenUI Lang을 스트리밍 → 토큰이 도착하는 대로 렌더러가 차트 · 폼 · 표 · 레이아웃을 점진 렌더. JSON 스키마 방식 대비 토큰·지연 비교 수치는 README에 없지만, DSL 설계 의도는 명확 — UI를 위해 특화된 표기가 자유 텍스트보다 토큰 효율·렌더 안정성에서 유리하다는 가정. **컴포넌트 허용 목록 기반**이라 모델이 임의 컴포넌트를 발명하지 못하게 막는 안전 설계가 내장돼 있다.

> [!warning] 이름 도용 토큰 존재 — "공식 코인 없음" 경고
> README에 "공식 코인 없음" 경고문 포함. 암호화폐 사기형 이름 도용이 붙은 프로젝트는 오픈소스 신뢰 판독 시 별도 주의 필요.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★18,581(볼트 실측 · +1,034/일 가속 — 12-04 릴리스 후 홍보 효과 가능성) · MIT · TypeScript · 패키지 17종(lang-core 프레임워크 무관 파서 · LangChain/LangGraph AG-UI 연동 · react-email · A2UI v1.0 클라이언트 · CDN 번들 · CLI).
- **즉시 활용**: 조건부 YES — 에이전트 응답을 채팅 텍스트가 아닌 대시보드/폼으로 보여줘야 하는 웹앱에서 `npx @openuidev/cli create`로 붙일 수 있음. 단, 토큰·지연 이득은 스스로 측정해야 함(README 수치 없음).
- **6개월 영향력**: "생성형 UI"가 마크다운→전용 DSL로 이동하는 흐름. AG-UI · A2UI 표준 연동이 갖춰진 것이 채택 포인트.
- **대체 관계**: 채팅형 에이전트 UI의 텍스트 출력 + 별도 위젯 조합을 대체 후보. Vercel AI SDK 기반 생성형 UI 시도들과 경쟁.
- **허와 실**: 실 — 점진 렌더 아키텍처와 허용 목록 안전 설계는 구현돼 있고 패키지 생태계가 넓음. 허 — 효율 비교 수치 부재, "DSL이 더 효율적"은 미검증 가정.
- **액션**: 실제 에이전트 응답 스트림으로 토큰 수·TTFT를 JSON 스키마 방식과 비교 측정(볼트 측정값 부재 상태).

## 관련 페이지
- [[ui-ux-pro-max-skill]] — 규칙 데이터 접근 vs DSL 언어 접근
- [[ohmygame]] — 에이전트 제품화 인접
- [[ai-news]]

## 원본
- 출처: https://github.com/thesysdev/openui
- 검증: GitHub API 실측 2026-12-06 — ★18,581(수집기 17,547 대비 +1,034, 가속) · MIT · 릴리스 12-04. 기능 설명은 수집기 판독 인용
- 신뢰도: ⭐⭐ (★18.6k · 효율 수치 미공개)

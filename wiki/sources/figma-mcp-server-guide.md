---
title: figma/mcp-server-guide — Figma 공식 MCP 서버 연결 가이드 + 에이전트 스킬(캔버스 쓰기·디자인→코드)
type: source
domain: video-saas
tags: [video-saas, mcp, figma, design-to-code, agent-skills, design-tool, pricing-gate]
created: 2026-12-07
updated: 2026-12-07
sources: [https://github.com/figma/mcp-server-guide]
reliability: medium
---

# figma/mcp-server-guide — ★2,484

**URL**: https://github.com/figma/mcp-server-guide
**지표**: ★2,484(12-07 볼트 API 실측 · 수집기 12-07 2,483 — 대차 없음) · 오늘 +160 · **라이선스 미표기**(API 확인) · 생성 2025-08-05 · 마지막 push 12-03

## 핵심 인사이트
> [!insight] **디자인 도구가 에이전트의 양방향 I/O가 됐다 — 읽기(디자인→코드)를 넘어 쓰기(캔버스 생성·수정)까지**
> Figma 공식 원격 MCP 서버(`https://mcp.figma.com/mcp`)를 VS Code · Cursor · Claude Code 등에 붙이는 설정법+스킬 모음. 기능: 선택 프레임→코드 생성, 변수·컴포넌트·레이아웃 데이터 추출, Code Connect로 기존 컴포넌트 재사용, **캔버스 쓰기**(프레임·컴포넌트·변수·오토레이아웃 생성·수정 — 원격 서버 전용), 웹페이지→Figma 디자인 변환(롤아웃 중). 디자인→코드와 코드→디자인이 모두 에이전트 호출 하나가 됐다는 것이 본질 — 디자인 파일이 "문서"에서 **에이전트 작업 공간**으로 격상.
> 🎯 볼트 재분류: 수집기 ai-news → **video-saas**. 내 SaaS의 UI 제작 파이프라인에 직결되는 디자인 도구 축.

> [!warning] 무료 계정은 월 6회 — 에이전트 자동화에는 요금제가 걸림돌
> **Starter 또는 View/Collab 시트는 월 6회 호출까지만**, Dev/Full 시트(유료)만 분당 제한(REST API Tier 1 수준). 캔버스 쓰기는 베타 중 무료지만 **이후 사용량 과금 예정이 문서에 명시**돼 있다. 에이전트 루프(읽기→수정→확인)는 호출 수가 사람보다 훨씬 크므로 무료 등급으로는 시험 수준. 가이드 레포 자체는 라이선스 미표기.

## 도메인별 추출 (video-saas)
- **기능 벤치마킹**: 내 SaaS 구현 난이도 낮음 — MCP 서버 연결은 설정 문제이고, 실제 가치는 Figma 쪽 데이터 모델(변수·컴포넌트·오토레이아웃)이 에이전트에 얼마나 충실하게 노출되느냐. 캔버스 쓰기 기능 목록(프레임·컴포넌트·변수·오토레이아웃)이 내가 만들어야 할 기능 명세와 사실상 동일한 수준.
- **워크플로우**: 캔버스 쓰기(초안 생성) → 선택 프레임→코드 생성 → 브라우저 확인 → 캔버스 수정 — "디자인-코드 동기화"가 사람 리뷰 포인트만 남는 루프. 웹페이지→Figma 변환이 롤아웃되면 경쟁 사이트 리버스 엔지니어링도 같은 파이프라인에 들어온다.
- **디자인 레퍼런스**: [[ui-ux-pro-max-skill]]·[[awesome-design-md]](12-06 수록)이 "규칙 문서로 스타일 전달"이라면 Figma MCP는 "실제 컴포넌트 DB(Code Connect)로 전달" — 추상 규칙 vs 구체 컴포넌트의 두 축. 실제 제품 UI를 재현하는 정확도는 후자가 구조적으로 유리.
- **경쟁 우위 빈틈**: 요금 구조가 에이전트 시대와 어긋난다 — 사람용 월 6회 제한을 에이전트 루프에 그대로 적용하면 무료 진입이 막힌다. 에이전트 호출량 기반 요금제를 재설계하는 툴이 나올 틈. [[After-Effects-MCP]] 같은 커뮤니티 MCP와 달리 공식 서버라 정책 변경이 곧 기능 변경.

## 관련 페이지
- [[Figma]] — 공식 조직(신설 엔티티)
- [[ui-ux-pro-max-skill]] — 규칙 문서 축과 대비
- [[awesome-design-md]] — DESIGN.md 큐레이션 축과 대비(12-06 수록)
- [[After-Effects-MCP]] — 커뮤니티 디자인 도구 MCP 선례
- [[에이전트-스킬]] — 스킬 모음 형태

## 원본
- 출처: https://github.com/figma/mcp-server-guide
- 검증: 볼트 GitHub API 실측 2026-12-07 — ★2,484(수집기 2,483 대비 +1, 대차 없음) · 라이선스 미표기 · push 2026-12-03
- 신뢰도: ⭐⭐ (공식 조직 가이드 · 기능·요금 명시는 README 원문 수집기 판독 인용 · 직접 연결 실측 미실시)

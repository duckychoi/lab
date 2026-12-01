---
title: "rtk-ai/rtk — 에이전트가 읽는 셸 출력을 압축하는 Rust CLI 프록시 (★88k · v1.3.0 — deny 규칙 줄-연속 우회 결함 수정)"
type: source
domain: ai-news
tags: [ai-news, github-trending, token-saving, claude-code, rust, cli, hook, release-trigger]
created: 2026-11-22
updated: 2026-12-01
sources: [https://github.com/rtk-ai/rtk]
reliability: high
---

**GitHub**: ★88,381(볼트 API 12-01 · 수집기 11-30 88,250 → +131) · fork 5,695 · Rust · Apache-2.0(CLI) + BUSL-1.1(`engine/`, README 14행 배지 볼트 확인) · 생성 2026-01-22

## 핵심 인사이트
> [!insight] 절감률의 분모를 스스로 밝힌 드문 토큰 절약 도구
> 훅으로 `git status` → `rtk git status` 처럼 셸 명령을 바꿔치기해 테스트는 실패만, diff · log · lint 는 요약만 에이전트에 전달(100+ 명령, 명령당 25ms 미만 자칭). 필터 실패 시 원본 출력 · 종료코드 유지, `rtk bypass` 우회, `rtk gain` 으로 로컬 절감량 집계. **README 가 "명령 출력 90% 절감 ≠ 비용 90% 절감"(명령 출력은 입력 토큰의 일부) · 토큰 수는 `bytes/4` 추정치라고 명시**(수집기 판독) → [[자기제한-명시]].

> [!warning] 수치의 출처
> - "파이프라인"(큰 파일 읽기를 저가 모델에 위임 등)의 최고 사례 **총비용 −20.2% 는 작성자 자체 벤치마크**(README 55행 "author's benchmark", 볼트 확인).
> - 기본 훅은 Read/Grep/Glob 같은 내장 도구는 건드리지 않는다 → 절감 폭은 세션의 셸 출력 비중에 좌우.
> - `engine/` 은 BUSL-1.1, 유료 RTK Pro(전사 게이트웨이) 유도 포함.

## 도메인별 추출 (ai-news)
- **신뢰도**: ⭐⭐⭐⭐ — ★87k · 한계 자기 명시 · 독립 측정은 없음.
- **즉시 활용**: ✅ YES — Claude Code 에 `rtk init -g` 한 줄. 효과는 `rtk gain` 으로 **내 세션에서 직접** 잰다.
- **6개월 영향력**: 컨텍스트 절약이 모델 쪽([[SparseRead]] 의 노출 예산)과 도구 출력 쪽(rtk · [[context-mode]])에서 동시에 진행.
- **대체 관계**: [[context-mode]] (도구 출력 샌드박스)와 목적이 겹친다. [[OmniRoute]] 는 rtk 를 구성요소로 언급.
- **허와 실**: 90% 는 셸 출력 한정. 총비용 기준 최고 사례가 −20.2%(자체 측정).
- **액션**: 설치 시험 → `rtk gain` 1주 기록(actionable 등록).

## 🔄 2026-12-01 — v1.3.0 릴리스 트리거로 재등장 (11-30 자동수집)
**릴리스 v1.3.0 2026-11-30T08:01Z(커밋 `b3693b4` · 직전 정식 v1.2.1 — 사이에 rc 다수 · 볼트 API 공개 시각 일치 확인)**. 릴리스 노트(8,047자 · "BREAKING" 0건 — 브레이킹 없음) 기준:
- **기능 2개**: ① terraform · nix · ansible · opentofu 출력 필터(인프라 CLI 사용자 한정) ② recall 출력량 호출 단위 트래킹
- 🔴 **보안 관련 버그 수정 3건(수집기 릴리스 본문 판독 인용)**: `permissions` — **줄 연속(`\`)으로 명령을 쪼개면 deny/ask 규칙이 빠지던 결함 수정**(3커밋) · `hook` — 읽을 수 없는 Gemini 설정 파일에서 fail-closed · `delegate-reads`가 이미지 · PDF까지 우회시키던 문제 수정
- **볼트 판정(11-30 선제 · 금일 확정)**: 릴리스 트리거 기준에 **④ 보안 경계 우회 수정(권한 · 샌드박스 · 인증 관련)** 을 추가 — 패치여도 에이전트 보안 정책의 결함은 ③정책 변경과 같은 층. **v1.3.0은 ④ 성립** (순수 기능 추가 마이너는 여전히 비트리거 · [[pi-agent-harness]] 판정 ②와 한 쌍)
- **실용성**: Claude Code 훅으로 rtk를 쓰는 경우 **deny 규칙이 줄 연속으로 우회되던 결함이 고쳐졌으므로 업데이트 가치가 있다** — 권한 규칙에 의존하는 세션은 v1.2.1 이하를 신뢰하면 안 된다
- 토큰 절감률에 대한 새 수치는 노트에 없음(확인 경로: 릴리스 본문 전체 — 수집기 판독)

## 관련 페이지
- [[context-mode]] · [[SparseRead]] · [[OmniRoute]] · [[Claude-Code-워크플로우]] · [[자기제한-명시]]
- [[pi-agent-harness]] — 같은 "마이너 릴리스 트리거" 판정 계열 (②브레이킹 vs ④보안 수정)

## 원본
- 출처: https://github.com/rtk-ai/rtk
- 확인 범위: GitHub API(12-01 ★88,381 · v1.3.0 공개 시각 일치) · README 14행(라이선스 배지) · 55행(20.2% author's benchmark) 볼트 판독 · 🔴 "≠ 비용" 문장 · bytes/4 는 수집기 판독(볼트 grep 은 이미지 alt 텍스트만 적중) · v1.3.0 릴리스 노트 내용은 수집기 11-30 본문 판독 인용 · 실행 0
- 신뢰도: ⭐⭐⭐⭐

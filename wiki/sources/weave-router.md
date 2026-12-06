---
title: weave-router — 요청마다 모델을 고르는 Anthropic/OpenAI/Gemini 호환 라우터 (HMM 분류기 · 자체 호스팅 가능)
type: source
domain: ai-news
tags: [ai-news, github-trending, llm-router, cost-optimization, self-hosting, self-limiting, go]
created: 2026-12-06
updated: 2026-12-06
sources: [https://github.com/weave-os/router]
reliability: medium
---

# weave-router — ★5,719

**URL**: https://github.com/weave-os/router
**지표**: ★5,719(12-06 볼트 API 실측 · 수집기 12-05 5,709 — +10) · Trending Go · Apache-2.0 · Go · 생성 2026-04-27 · 최신 릴리스 router-v0.2.39(2026-11-20)

## 핵심 인사이트
> [!insight] **"지는 결과까지 공개한" 라우터 벤치 — 저자 스스로 낸 결론은 "싸지만 최상위 단일 모델보다 약간 낮음"**
> Claude Code · Codex · Copilot · OpenCode · pi 앞에 붙는 프록시. HMM 분류기 정책이 요청별로 활성 모델 중 하나 선택(스트리밍 · 도구 호출 · 비전 지원). `npx @weave-os/router --claude`로 호스팅판 연결, Docker + Go 1.26 + Postgres 자체 호스팅. 레포 설명의 "비용 40–70% 절감"은 마케팅 문구지만 **bench/README가 지는 결과까지 공개**: Atlas QnA 라우터 47.6% vs 단일 모델(Sol) 53.2%(청구 $262 vs 정가 $445) · Terminal-Bench 4 라우터 24.6% vs Sol 30.3%(p=0.29, $399 vs $633) · OpenRouter auto-beta와는 60.1% vs 60.9% 동률(Δ −0.8pp, CI −8.2~+6.6). [[자기제한-명시]] 관점 — 마케팅 문구와 벤치 페이지가 동시에 존재하는 이중 구조: **벤치는 정직, 설명줄은 과장**. 판단 기준은 벤치 쪽.

> [!note] 라우터 청구 비용 재현에는 Weave 분석 키 필요 — 자체 한계 명시
> 벤치 재현 조건의 일부가 벤더 종속(분석 키)이라는 점을 스스로 적어둠.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★5,719(볼트 실측) · Apache-2.0 · Go · 벤치 수치는 저자 공개(비교 근거 존재 — 규칙 목록만 있는 스킬류와 차등).
- **즉시 활용**: YES(실험) — 비용 민감한 에이전트 운영에서 "품질 하락 폭을 감수할지" 판단할 근거가 공개된 드문 라우터. 자체 호스팅판으로 실측 가능.
- **6개월 영향력**: 모델 선택을 애플리케이션 밖 인프라 계층으로 밀어내는 흐름. 라우터 벤치가 "이긴다"가 아니라 "얼마나 진다/비슷한데 얼마나 싸다"를 정면으로 쓰는 형식이 표준이 되면 좋다.
- **대체 관계**: OpenRouter auto(60.9%)와 동률(60.1%) — 차별점은 자체 호스팅 · HMM 정책 가시성 · 프록시 위치(에이전트 하네스 바로 앞).
- **허와 실**: 허 — "40–70% 절감" 설명줄(실측으로는 $445→$262 = 41%는 Atlas QnA 한정). 실 — 벤치 표의 패배·동률 공개와 p=0.29 표기.
- **액션**: 자체 호스팅판을 로컬 워크플로우 앞에 붙여 실제 세션 비용·품질 로그 수집.

## 관련 페이지
- [[자기제한-명시]] — 마케팅 문구 vs 정직한 벤치의 이중 구조
- [[agent-beacon]] — 에이전트 운영 인프라(Go · 자체 호스팅)
- [[pi-agent-harness]] — 에이전트 하네스 앞단 인접
- [[ai-news]]

## 원본
- 출처: https://github.com/weave-os/router
- 검증: GitHub API 실측 2026-12-06 — ★5,719(수집기 5,709 대비 +10) · Apache-2.0 · router-v0.2.39. 벤치 수치는 수집기 판독 인용(bench/README 직접 대조 미실시)
- 신뢰도: ⭐⭐⭐ (저자 공개 벤치 · 일부 마케팅 문구 병존)

---
title: "LightDecision-1 — 선택지별 확률을 한 번의 순전파로 내는 4B · 27B 멀티모달 결정 모델 (순서 불변 헤드 · 11.03×)"
type: source
domain: local-llm
tags: [local-llm, slm, decision-model, system-one, low-latency, agent]
created: 2026-12-01
updated: 2026-12-01
sources: [https://huggingface.co/papers/2611.37375]
reliability: medium
---

# LightDecision-1 — System-1 결정 모델

**URL**: https://huggingface.co/papers/2611.37375 (arXiv 2611.37375 · 게재 2026-11-27)
**지표(볼트 2026-12-01 API 실측)**: 업보트 **50** (수집기 11-30 34 → +16 자연 드리프트 · 11-30 페이지 5위) · 소속 **The Chinese University of Hong Kong** · githubRepo `LightDecision/lightdecision-1` ★ **27** (Python · MIT · 11-25 생성) · 저자 11명

## 핵심 인사이트
> [!insight] **[[System-One-모델]] 의 구조적 진화 — "생성 후 점수화"를 "순서 불변 헤드 1회 순전파"로 바꿨다**
> 자연어 선택지 집합(행동 또는 답)에 대해 **순서 불변(permutation-equivariant) 헤드**로 확률 분포를 한 번에 출력한다. 선택지마다 별도 브랜치 + 공유 prefix로 지연 감소 — **27B · 2,048토큰 · 128선택지에서 11.03×**. **순서를 바꾸면 선택 뒤집힘 0%**(표 3 · 경쟁 모델 0.69–15.28%) — 선택지 순서 편향이 구조적으로 제거됐다.
> 🎯 볼트 [[System-One-모델]] 이 "생성 대신 점수화"로 정의해 온 축에서, 이 모델은 점수화조차 **선택지 수에 비례해 늘지 않는 단일 패스**로 압축했다. P95 지연 0.76 s.

**본문 표 1 (수집기 판독 인용)**: 27B GameWorld PG **41.33**(차순위 GPT-6 Luna Decisions 36.03, +5.3) · Habitat 48.67(GPT-5.5 47.33, +1.3) — 초록 수치와 일치.

> [!warning] 지는 행 — 보상 모델 · 지식 과제는 못 이긴다 (표가 스스로 공개)
> - **VLRewardBench 73.21 < WeMM-JEV-27B 75.77 · Perplexity Decider-V1 75.49 · Jev 1.14 75.41** — 보상 모델 용도는 기존 Jev 계열이 앞선다
> - MMMU-Pro 53.18 < Jev 1.14 54.74
> - 4B: VLRewardBench 68.51 < Intern-Decision-4B 68.55(근소) · ALFRED 13.33 = Intern 동률
> - 📌 [[자기제한-명시]] 양성 방향 — 이긴 지표(게임 · 에이전트)와 지는 지표(보상 · 지식)를 같은 표에 나란히. 용도 경계가 명확한 것이 강점이기도 하다

## 도메인별 추출 (local-llm)
- **신뢰도**: ⭐⭐⭐ — 업보트 50 · MIT 코드(★27) · 지는 행 자발 공개 · 볼트 직접 본문 판독 0
- **실용성 판단**: 4B 변형은 엣지 결정(게임 에이전트 · UI 행동 선택) 후보 — 선택지가 명시된 과제 한정. 개방형 텍스트 생성 · 보상 판정엔 부적합
- **트레이드오프**: 저지연(+11.03×) vs 보상 · 지식 열위(−2.2p 이하) — 용도를 "명시적 선택지 저지연 결정"으로 좁히면 이긴다
- **Hermes 적용**: 볼트 에이전트 워크플로우의 "행동 선택" 단계(예: Remotion 장면 분기)에 4B를 붙일 수 있는 자리 — 단 검증은 게임 · 에이전트 벤치
- **오픈소스 구현체**: https://github.com/LightDecision/lightdecision-1 (MIT)
- **액션**: star — [[System-One-모델]] 표본으로 추적, 4B 엣지 배포 조건(하드웨어 · 토큰/초)은 미보고라 재방문 시 확인

## 관련 페이지
- [[System-One-모델]] — 구조적 진화 표본 (표본 5)
- [[SO-Arena]] — 결정 모델 신뢰성 측정 벤치
- [[AutoTrust-JEV-27B]] — 같은 27B급 Jev 계열 비교군
- [[Jeveration]] — 단일 패스 병렬 예측 계열
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/papers/2611.37375 · https://github.com/LightDecision/lightdecision-1
- 검증: 볼트 HF papers API(2026-12-01) 업보트 50 · githubRepo 일치 · publishedAt 11-27 일치 · GitHub API ★27(MIT). 표 1·3 수치는 수집기 11-30 판독 인용
- 신뢰도: ⭐⭐⭐ (업보트 50 · MIT · 지는 행 공개 · 볼트 직접 본문 판독 0)

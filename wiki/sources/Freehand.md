---
title: "Freehand — bash 1개 + 자기 메모리 + 비용 미터만 주는 1자 하네스가 11개 설정 전부에서 우세, 단 하위 모델에선 역전 (arXiv 2612.02442)"
type: source
domain: ai-news
tags: [ai-news, arxiv, harness, agents, cost, evaluation]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/papers/2612.02442]
reliability: medium
---

**HF 업보트**: 84(볼트 12-02 실측 = 수집기 일치) · 코드 microsoft/FreeHand ★14(볼트 12-02 실측 — 수집기 ★10) · 소속 [[Microsoft]] Research · 게재 2026-12-01

## 핵심 인사이트
> [!insight] 하네스를 최소화하면 강한 모델에서 점수와 비용이 동시에 개선된다 — 단 그것은 모델이 충분히 강할 때만 성립하는 명제다
> 프롬프트 규칙 · 도구 세트 · 타임아웃 · 임계치 압축을 전부 없애고 **bash 1개 + 모델이 직접 편집하는 transcript.json 메모리 + 비용 미터**만 제공(정적 프리픽스 ~0.35K 토큰 · Codex ~15.1K · Claude Code ~8.5K).

## 도메인별 추출 (ai-news)
- **수치(표 2, 고추론)**: Terminal-Bench 4 GPT-6-astra 57.1(Codex 54.6 · $3.12 vs $5.88) · Opus 5.5 61.9(Claude Code 54.9) · Gemini 4 Carbon 57.1(Gemini CLI 49.5), OSWorld 2.1 Astra 76.2(Codex 68.3). 표 9: 1자 하네스 대비 평균 **+5.1pp(95% CI +3.3~+7.0) · 비용 −49.2%**, 설정별 최강 기준선 대비로는 +2.7pp.
- **지는 행**: ① 표 7 — **하위 모델에선 1자 하네스가 이김**: GPT-6 Sol Codex 34.9 vs Freehand 29.2 · Sonnet 5.5 Claude Code 41.6 vs 34.9 · DeepSeek V4.1 Flash 28.9 vs 23.8 ② 표 11 — 개별 설정 비교는 Holm 보정 후 대부분 비유의(TB4 Astra vs Codex +2.5pp · p_Holm 1.00), 유의성은 설정 통합에서 나옴 ③ 표 6 절제 — **자기 메모리 관리를 빼도 점수 거의 동일**(TB4 56.8 vs 57.1 · ALE 67.7 vs 67.5), 효과는 주로 비용/토큰 쪽 ④ TB-Science Astra는 Codex보다 느림(58.9 vs 35.3분).
- **즉시 활용**: 부분적 — [[하네스-설계-축]] 접점: Opus · GPT-6급에서는 "규칙을 덜 주는 쪽"의 정량 근거, Sonnet급 이하에서는 기존 하네스 유지가 맞다는 반례를 동시 제공.
- **6개월 영향력**: "하네스는 모델 능력의 보완재가 아니라 하한 모델용 교정기"라는 관점이 확산되면 에이전트 제품 설계(프롬프트 규칙 축적 방식)의 방향이 바뀔 수 있음.
- **액션**: star. 상위 모델 워크플로우에서 규칙 축소 실험의 참고 데이터로 사용.

> [!insight] [[자기제한-명시]] 긍정 사례 — 초록이 역전을 스스로 명시
> 초록 "with lower-tier models the first-party harnesses win again" — 자기 주장의 경계를 초록 단계에서 그어둔 유형.

## 관련 페이지
- [[Microsoft]] · [[EnvOpt]] · [[EvalOpt]] (같은 그룹 3편 — 공통 저자 6명) · [[하네스-설계-축]] · [[자기제한-명시]] · [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2612.02442 · 코드 https://github.com/microsoft/FreeHand
- 확인 범위: HF papers API(업보트) · GitHub API(★) 12-02 실측 / 표 2·5·6·7·9·11은 수집기 arXiv HTML 열람
- 신뢰도: ⭐⭐⭐ (up 84 · ★14)

---
title: "InnovatorVL-v2 — 과학·산업용 9B 멀티모달 LLM(Qwen3.5-9B-Base · VEC-RL · MergeMix)"
type: source
domain: ai-news
tags: [ai-news, hf-paper, multimodal, vlm, science, vec-rl, mergemix, qwen]
created: 2026-12-16
updated: 2026-12-16
sources: [https://huggingface.co/papers/2612.21257, https://github.com/turturturturtur/InnovatorVL-v2-eval-harness]
reliability: medium
---

**논문**: arXiv 2612.21257 · 업보트 **30**(볼트 HF API 재확인 일치) · 게재 2026-12-14 · 공개된 것은 **평가 하니스 레포**(turturturturtur/InnovatorVL-v2-eval-harness) — 모델 가중치 공개 표기 없음

## 핵심 인사이트
> [!insight] 9B 밀집 모델이 22개 벤치에서 "카테고리 전부 1위"를 주장 — 그러나 공개된 것은 하니스뿐, 가중치는 미공개
> Qwen3.5-9B-Base 기반 9B 멀티모달. 파이프라인: 공개 코퍼스 체계적 선별(**재귀적 자기개선 기반 데이터 점수화**) → 개발셋 **오답 유형에서 근거 기반 지시문 합성** → **MergeMix** 프록시 기반 혼합비 최적화 → **VEC-RL**(시각 근거 보정 RL: 결과 조건부 시각 크레딧으로 시퀀스 어드밴티지를 토큰별 재분배). 22개 벤치 평균: 일반 80.18 / 과학 59.71 / 공간 61.56 — "비교 대상 전 카테고리 1위, Qwen3.5-9B 대비 일반 +3.32·과학 +17.70, 22개 중 21개 우세"(저자 주장).

> [!warning] "1위"의 비교군과 가중치 공개 여부를 모른다
> "전 카테고리 1위"의 비교군 목록·규모가 초록에 없음([[한정어-탈락]] 상대 비교 무수치형의 사촌 — 수치는 있으나 분모 미기재). **공개된 것은 평가 하니스 레포뿐** — 가중치·학습 코드 공개 표기 없음. 재현 경로가 "하니스로 다른 모델을 검증"하는 방향뿐. 저자 소속도 초록 판독 필요.

## 도메인별 추출 (ai-news 템플릿)
- **신뢰도**: 업보트 30 · 벤치 22개 수치 동봉(초록) · 단 가중치 미공개 → medium.
- **즉시 활용**: NO — 가중치 없음. 하니스는 과학·산업 VLM 평가 프레임 후보(재사용 가능).
- **6개월 영향**: 9B 밀집에서 과학 VLM 좌표(Qwen3.5 +17.70 주장)가 재현되면 로컬 과학 보조 모델의 후보군이 넓어진다. VEC-RL(토큰별 크레딧 재분배)은 RLHF 이후 정책그래디언트 변종으로 추적 가치.
- **대체 관계**: [[Qwen]] 계열 파인튜닝 계보 — 베이스가 볼트 기보유 Qwen3.5 계열이라 좌표 연결 용이.
- **허와 실**: MergeMix·VEC-RL 등 기법명이 밀도 높은 "기법 쇼케이스"형 초록 — 각 기법의 기여 분해(ablation)는 본문 필요.
- **액션**: 없음 — 가중치 공개 시 재판정.

## 관련 페이지
- [[Qwen]] — 베이스(Qwen3.5-9B-Base) 소속 갱신
- [[clef-2]] — 같은 배치 Qwen 백본 제품(Cloudflare) — "백본 + 독자 헤드" 공통 패턴
- [[DeepSeek-V4.1-Flash-1214]] — 같은 배치 모델 평가 축(카드 표 vs 논문 표)
- [[VLA]] — 멀티모달이 로봇으로 넘어가는 축의 반대 방향(산업·과학)

## 원본
- 출처: https://huggingface.co/papers/2612.21257 (arXiv 2612.21257 · eval-harness turturturturtur/InnovatorVL-v2-eval-harness)
- 신뢰도: ⭐⭐ (업보트 30 · 가중치 미공개 · 비교군 미기재)

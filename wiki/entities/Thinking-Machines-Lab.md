---
title: "Thinking Machines Lab"
type: entity
domain: local-llm
tags: [local-llm, ai-news, entity, org, moe, multimodal, open-weights]
created: 2026-11-22
updated: 2026-12-15
sources: [Inkling.md, Inkling-2-Mini-GGUF.md, Inkling-2-Mini-Base.md]
reliability: medium
---

## 개요
HF 조직 `thinkingmachines`. 볼트 소스 3건: [[Inkling]] (2026-07-18 · 975B/41B 멀티모달 MoE)와 [[Inkling-2-Mini-GGUF]] (2026-11-22 · 26.4B · 활성 3.4B · 루프형)와 [[Inkling-2-Mini-Base]] (2026-12-15 수록 · 공식 베이스).

## 2026-11-22
- 🆕 `thinkingmachines/Inkling-2-Mini` — Apache-2.0(별도 AUP) · dl 7,944 · 좋아요 3,417 · 생성 2026-11-17(볼트 HF API). 가운데 12층을 3회 반복하는 루프형 MoE → [[파라미터-다중표기]].
- 카드가 **지는 행을 함께 공개**했다(Qwen3.8-27B 대비 9행 · 비환각률 63.4% vs 71.4%).
- 다운로드는 [[unsloth]] GGUF(238,152)가 약 30배 → [[원본-파생-역전]].

> [!warning] 미확인
> 조직 실체(법인 · 인력)는 볼트가 따로 확인하지 않았다. 07월 [[Inkling]] 페이지의 "정체 미검증" 표시는 그대로 유효하다.

## 🔄 2026-12-15 — 공식 베이스 후출: "파생 선출·본체 후출" 시간차 출시 완주
- 🆕 **[[Inkling-2-Mini-Base]]** (Apache-2.0 · dl30 4,565 · ♥379 · API created **2026-12-09** — 볼트 HF API 실측 · 카드 표기 릴리스 12-11 · 카드 전문 열람) — 사후학습 전 **베이스** 모델. 챗판 Mini(11-17) → 커뮤니티 파생 GGUF(11-22)·Uncensored(11-24) → **공식 Base(12-09)**. 같은 조직이 챗판과 베이스판을 **시차를 두고** 출시한 2번째 완주 사례 — 파생 커뮤니티가 베이스를 요구하면 제작사가 낸다는 구조가 공식화([[베이스모델-선공개]]).
- 📌 볼트는 파생을 먼저 기록했고 원본 계열(Base)이 2~3주 늦게 도착 — 11-25 수집 제외 규칙("역방향 활용") 하에서도 **원본 자료는 영구 손실이 아니라 후출된다**는 재확인. [[원본-파생-역전]]의 시간축 반대 표본. Base dl30 4,565 vs 파생 GGUF 대규모 dl — [[unsloth]] 경유 재포장 우위 구조는 유지.
- ⚖️ 카드가 정직: 벤치 미공개 · 안전 사후학습 없음 · 챗봇 용도는 Mini 권장 명시([[자기제한-명시]] 긍정). 조직 실체 미검증 경고(11-22)는 그대로 유효.

## 관련 페이지
- [[Inkling]] · [[Inkling-2-Mini-GGUF]] · [[Inkling-2-Mini-Base]] · [[unsloth]] · [[파라미터-다중표기]]

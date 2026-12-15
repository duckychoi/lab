---
title: "Inkling-2-Mini-Base — 24층 MoE에 12층 가중치 공유 3회 루프(사후학습 전 멀티모달 베이스)"
type: source
domain: local-llm
tags: [local-llm, hf-model, base-model, looped-transformer, moe, weight-sharing, 512k-context, nvfp4]
created: 2026-12-15
updated: 2026-12-15
sources: [https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base]
reliability: high
---

**모델**: thinkingmachines/Inkling-2-Mini-Base · 다운로드 **4,565**(30일) · ♥**379**(볼트 API 재확인 · created 2026-12-09) · Apache-2.0 · 카드 표기 릴리스 2026-12-11 · 카드 전문 열람 + "Model provider: Thinking Machines Lab, Inc." 명시 · 사후학습 전(post-training) **베이스** 모델

## 핵심 인사이트
> [!insight] "층수를 늘리는" 대신 "같은 가중치를 다시 방문하는" 구조 — 26.4B 총·5.4B 활성, 512K 컨텍스트
> 24층 MoE(128 experts 중 8 활성)에 **중간 12층 가중치를 3회 루프로 공유** — 총 26.4B, 활성 5.4B(1패스 기준 3.4B). 컨텍스트 **512K**. 메모리: 단일 체크포인트로 **~20GB NVFP4/MXFP8** — DGX Spark 1대 또는 32GB+ VRAM. SGLang · vLLM · HF 지원, Tinker 플랫폼 LoRA. 볼트 관점: 11-22 배치에서 루프 구조(LING-A 계열)를 이미 추적했고, 이번엔 **정식 릴리스 베이스**로 도착 — [[루프-트랜스포머]] 신설의 핵심 표본 2. 관측 포인트: 볼트에 이미 [[Inkling-2-Mini-GGUF]]·[[Inkling-2-Mini-Uncensored-GGUF]] **파생이 먼저** 있었고 공식 Base가 나중에 도착(파생 선출·본체 후출 순서 역전 표본). domain을 local-llm으로 한 이유: 형제 [[Inkling-2-Small]]가 local-llm 도메인(12-13 재분류 선례 준용).

> [!warning] 벤치 미공개 · 안전 사후학습 없음 — 챗봇 용도 금지 명시
> 카드가 정직하다: **벤치마크 점수 미공개**, 안전 사후학습 미적용, 챗봇 용도는 Inkling-2-Mini(사후학습판) 권장. 용도는 페르소나 파인튜닝 · 해석가능성 연구 · 도메인 전문화용 원재료. [[베이스모델-선공개]] 축의 정석 표본 — 파생 커뮤니티가 베이스를 요구하면 제작사가 낸다는 구조가 공식화.

## 도메인별 추출 (local-llm 템플릿)
- **구조**: 24층 MoE · 128 experts/8 활성 · 중간 12층 ×3 루프 공유 — 활성 5.4B(1패스 3.4B)로 26.4B급 표현력을 벌려는 설계.
- **하드웨어**: ~20GB NVFP4/MXFP8 단일 체크포인트 — DGX Spark 1대 또는 32GB+ VRAM. [[Inkling-2-Mini-GGUF]] 계열 양자화와 좌표 정렬 필요.
- **벤치**: 미공개(카드 명시) — 성능 판단은 사후학습판 Inkling-2-Mini 기준으로만 가능.
- **즉시 활용**: 조건부 — 파인튜닝 실험용(Tinker LoRA) OK, 챗 용도 NO(카드 경고).
- **커뮤니티 좌표**: 볼트 기보유 파생 2건(GGUF · Uncensored)이 본체보다 먼저 — [[파생-본체-순서역전]] 관측.
- **액션**: [[Inkling-2-Mini-GGUF]] 페이지에 공식 Base 출처 링크 역방향 보강.

## 관련 페이지
- [[Inkling-2-Mini-GGUF]] · [[Inkling-2-Mini-Uncensored-GGUF]] — 기보유 파생(본체보다 먼저)
- [[Inkling-2-Small]] — 형제(local-llm 재분류 근거)
- [[루프-트랜스포머]] — 신설 개념(ACE-Music · Inkling · ZAYA1.5)
- [[베이스모델-선공개]] — 파생 선출 구조 축

## 원본
- 출처: https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base
- 신뢰도: ⭐⭐⭐ (카드 전문 열람 · Apache-2.0 — 벤치 미공개는 카드 자인)

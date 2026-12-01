---
title: Lucebox
type: entity
domain: local-llm
tags: [local-llm, gguf, inference-engine, hf-org, consumer-gpu]
created: 2026-12-01
updated: 2026-12-01
sources: [LuceLoop-26B-Fast-GGUF.md]
reliability: medium
---

# Lucebox

> [!insight] 핵심 인사이트 — **모델 파생이 아니라 "모델 + 전용 런타임"을 같이 파는 조직**
> HF 조직 실측(2026-12-01): **모델 18개**. 대표 파생 [[LuceLoop-26B-Fast-GGUF]](dl 29,258 · ♥86 · ♥64 → 86 하루 +22 성장 중). 런타임 레포 `Luce-Org/lucebox` ★**3,042**(C++ · Apache-2.0 — "이기종 하드웨어 & 소비자 GPU 추론 엔진").
> 🎯 **GGUF 파생(모델)과 추론 엔진(런타임)을 세트로 공개하는 구조** — llama.cpp 호환을 유지하면서 자체 `luce_server`를 병행. 조직 GitHub 명칭(Luce-Org)과 HF 명칭(Lucebox)이 다른 점은 추적 시 주의. 파생 모델 18개의 대부분은 볼트 미보유·미확인.

## 관련 소스
- [[LuceLoop-26B-Fast-GGUF]] — Inkling-2-Mini 간결 추론 튜닝 파생 (사고 토큰 −50% · 튜닝 방법 미기재 [!warning]) *(2026-12-01 신규)*
- HF 조직 나머지 17개 모델 — 볼트 미보유 (실측: 개수만)

## 관련 페이지
- [[Inkling-2-Mini-GGUF]] — 파생 원본 계열
- [[원본-파생-역전]] — 튜닝 파생 vs 재포장 판정
- [[local-llm]]

## 원본
- 조직: HF `Lucebox` (18모델 실측 · 2026-12-01) · GitHub `Luce-Org` ★3,042. 법인 상세는 볼트 미검증
- 신뢰도: ⭐⭐ (HF/GitHub 조직 실측 기반)

---
title: "Qwen4-35B-A3B — Qwen4 오픈 시리즈 첫 공개: 35B MoE(활성 3B) · 선형+희소 어텐션 하이브리드 · 1M 컨텍스트 · 비전 입력"
type: source
domain: local-llm
tags: [local-llm, slm, moe, hybrid-attention, long-context, gguf-inversion, qwen, arxiv-window]
created: 2026-12-06
updated: 2026-12-06
sources: [https://huggingface.co/Qwen/Qwen4-35B-A3B]
reliability: high
---

# Qwen4-35B-A3B — Qwen4 오픈 시리즈 첫 공개

**URL**: https://huggingface.co/Qwen/Qwen4-35B-A3B
**지표**: dl30 **63,617**(12-06 볼트 HF API 실측 · 수집기 12-05 33,535 — 하루 +30,082, **12-03 창 지연 해소 관측**) · ♥5,415(수집기 4,614) · safetensors 총 **56,823,261,843**(≈35B + n-gram 임베딩 20B + MTP 2B 정합 ✓) · Apache-2.0 · 생성 2026-12-03 · 공식 FP8 레포 별도 · **순위 기준 unsloth/Qwen4-35B-A3B-GGUF dl 7,423,061 → 배수 106.7배**(수집 시점 · 수집기 "약 107배" ✓ — 볼트 실측 시점 116.7배)

## 핵심 인사이트
> [!insight] 🏆 **[[원본-파생-역전]] 등재 — 비공식 GGUF 107배, Ming-Image(154배) 다음 2위급**
> 원본 dl30 33,535(수집 시점) vs **비공식** unsloth GGUF 3,578,373 — 약 **107배**. 재포장형(원본 모델을 GGUF로 재양자화 · 카드 교체)이라 "재배포형" 분류. 볼트 규약(Kolibri 선례 · [[Ming-Image-0.2-Design]] 154배)대로 **순위는 GGUF · URL은 원본**으로 기록. 공식 GGUF가 없어 커뮤니티 재포장이 사실상 표준 배포 경로가 된 상태.

> [!insight] 🏆 **[[지표-창길이]]·[[계수기-배수]] 역전 해소 — 12-03 추론이 하루 만에 관측으로 확인됐다 (볼트→수집기 루프 2번째)**
> 12-03 공개 하루 만 dl30이 12에 불과해 "트렌딩 1위 ↔ 다운로드 하위" 역전(12-03·12-04 2연속)이 관측됐고, 볼트는 "신규 대형 공개는 30일 창에 구조적으로 늦게 잡히므로 역전이 필연적 · 수일 후 해소"라고 추정했다. **12-06 실측 dl30 63,617 — 하루 +30,082로 정확히 그 예측대로 해소.** GGUF 배수도 106.7 → 116.7로 (역전이 아니라) 함께 상승. [[계수기-배수]] 12-05 등재 조항("창 길이의 구조")의 첫 검증 관측.

> [!insight] **차트가 이기는 것과 지는 것을 동시에 보여준다 — 에이전트 코딩 대폭 상승, 일부 열세**
> 카드 차트(이미지 직접 판독, 4모델 비교): **DeepSWE 61.8**(Qwen3.8-Flash-Next 58.7 · **Qwen3.8-27B 42.2** — 볼트 보유 모델 대비 +19.6) · NL2Repo 51.7 · AutomationBench-AA 57.9 · HealthBench Pro 47.4 · VideoIndex 52.9에서 1위. **지는 항목도 차트에 그대로**: Terminal Bench 4.1 21.2 < Flash-Next 24.2 · FrontierCode-AA 16.1 < 27.1 · APEX-Agents 59.0 < 61.0 · Briefcase Elo 1486 < 1567 · Work360 42.9 < 43.7 · GPQA 86.9 < Flash-Next 91.7 · 27B 89.2. Work360은 자체 벤치.

## 도메인별 추출 (local-llm)
- **아키텍처**: 35B 총 / 3B 활성(+ n-gram 임베딩 20B · MTP 2B 별도) MoE, 40층 = 10 × (Gated DeltaNet 선형 어텐션 3층 + Qwen Sparse Attention 1층, 2048토큰 예산), 전문가 256개 중 8+1 활성, 네이티브 1,048,576 컨텍스트, 비전 인코더 포함. `reasoning_effort` xhigh/high(기본)/low/off 4단계.
- **실용성 판단**: 활성 3B → 로컬 GGUF 실행 현실적(Strata 양자화 팩 기준 6GB GPU부터). 공개 2일 만에 파생(abliterated · Heretic · Uncensored · MLX · Strata 양자화 팩 등) 10개 이상이 트렌딩 80위 안 진입.
- **Hermes 적용**: **YES 후보 1순위** — 볼트 보유 [[Qwen3.8-27B]] 대비 에이전트 코딩 DeepSWE +19.6 · 활성 3B. GGUF 로컬 스모크 테스트로 확정 필요(actionable 등재).
- **트레이드오프**: GPQA 86.9 < 27B 89.2(일반 지식) · Terminal Bench 21.2 < Flash-Next 24.2 — 전방위 우위가 아니라 에이전트 특화.
- **오픈소스 구현체**: Apache-2.0 · 원본 + FP8 공식 · GGUF는 unsloth 등 비공식.

## 관련 페이지
- [[Qwen]] · [[Qwen3.8-27B]] — 소속 · 비교 기준(볼트 보유)
- [[원본-파생-역전]] — 107배 등재(재배포형)
- [[지표-창길이]] · [[계수기-배수]] — 역전 해소 첫 검증 관측
- [[MiniCPM5-15B-A2.5B]] · [[Ergo]] — 같은 배치 MoE
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/Qwen/Qwen4-35B-A3B
- 검증: HF API 실측 2026-12-06 — dl 63,617 · ♥5,415 · safetensors 총 56,823,261,843(합계 정합) · unsloth GGUF dl 7,423,061. 카드 차트 수치는 수집기 이미지 판독 인용
- 신뢰도: ⭐⭐⭐⭐ (safetensors 합계 실측 정합 · 차트는 이미지 판독 인용)

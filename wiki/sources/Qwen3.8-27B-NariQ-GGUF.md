---
title: Qwen3.8-27B-NariQ-GGUF — 27B를 10GB(3비트)에 담은 트렐리스 코드 PTQ, 단 전용 llama.cpp 포크 필수
type: source
domain: local-llm
tags: [local-llm, quantization, gguf, agent-model, trellis-ptq, qwen, on-device]
created: 2026-11-30
updated: 2026-11-30
sources: []
reliability: medium
---

# Qwen3.8-27B-NariQ-GGUF — nari-labs 에이전트용 양자화

**URL**: https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF
**지표(볼트 2026-11-30 API 실측)**: 30일 다운로드 **43,939** (수집기 11-29 39,569 → +4,370 · 누적 동일 — 생성 2026-11-20) · 좋아요 **324** (289 → +35) · Apache-2.0(원본 상속) · 수정 11-25 ✓ · 기술 보고서 arXiv 2611.26157 (볼트 미보유)

> [!insight] 핵심 인사이트 — **"n번째 GGUF"가 아니라 새 양자화 기법이다 — 그래서 판정 4를 통과했다**
> 원본 Qwen3.8-27B는 볼트 보유지만 이것은 **QTIP 기반 트렐리스 코드 PTQ, 실제 코딩 에이전트 트레이스로 보정**한 새 기법 — 같은 원본의 단순 n번째 재포장([[원본-파생-역전]] 판정 4 대상)이 아니라 방법론 신규성이 있다.
> **카드 표(자기신고 · Claude Code 하네스 3회 평균)**: DeepSWE v1.1 pass@1 — BF16(53.8GB) 39.8 · **3비트(10.1GB) 41.0** · 2.5비트(8.4GB) 41.9 · 2비트(6.8GB) 28.6. Terminal-Bench 2.1 62.6 · 63.8 · 60.2 · 52.4. AIME 25+26 97.7 · 98.3 · 96.5 · 86.0. RTX PRO 6000 디코드 4K 컨텍스트 3비트 88.9 tok/s vs Unsloth UD-IQ3_XXS 94.7.
> 🎯 **[[자기제한-명시]] 양성 사례** — "3비트 디코드는 비교 대상 UD-IQ3_XXS보다 느리다"(4K 88.9 vs 94.7 · 64K 70.7 vs 74.8)를 **같은 표에 나란히** 적었다 + "3회 평균 · 자사 측정이라 BF16 초과 수치는 잡음 범위일 수 있음" 한계 자인.

> [!warning] 런타임 종속성이 가장 큰 리스크 — **전용 llama.cpp 포크 필수**
> 기본 llama.cpp · Ollama · LM Studio **로드 불가**. 포크는 SM120(RTX PRO 6000) 최적화라 Ampere · Ada · Hopper · Apple에선 비슷한 GGUF보다 느림(**M3 Pro 3.8 tok/s**) · MTP 모듈 미포함 · KV 캐시 BF16.
> **지는 행**: MGSM 94.0 → 3비트 93.1 · 2.5비트 91.8. 2.5비트 Terminal-Bench 60.2 < BF16 62.6. **2비트는 전 항목 큰 폭 하락.**

## 도메인별 추출 (local-llm)

- **실용성 판단**: 조건부 YES — **24GB GPU 한 장에서 27B 에이전트 모델 ≈135K 컨텍스트**는 흔치 않은 선택지. 단 하드웨어가 SM120 계열이어야 의미가 있고, 그 외에는 속도가 나쁘다.
- **트레이드오프**: 3비트에서 정확도 유지(심지어 자기신고상 BF16 초과 — 잡음 가능) ↔ 디코드 속도 열위 + 런타임 종속. 2비트는 실용권 밖.
- **오픈소스 구현체**: 모델 Apache-2.0 + 기술 보고서 공개(arXiv 2611.26157) — 트렐리스 코드 PTQ 방법론 자체가 재현 대상.
- **Hermes 적용**: 에이전트 하네스 벤치(Claude Code 3회 평균)라 **에이전트 모델 선택 시 비교 좌표**로 유용. 한국어 MGSM 93.1(3비트) 확인.
- **신뢰도**: ⭐⭐⭐ 표는 자기신고(독립 재현 0)이나 지는 행 · 한계를 같은 표에 명시 — 카드 신뢰 구조는 양성.

## 관련 페이지
- [[Qwen]] · [[nari-labs]] — 원본 계열 · 업로더 (🆕 엔티티)
- [[원본-파생-역전]] — 판정 4(n번째 GGUF 제외)의 "신규 기법 예외" 적용 사례
- [[자기제한-명시]] — 느린 디코드를 같은 표에 나란히
- [[파라미터-다중표기]] — 3비트 10.1GB / 24GB GPU 적재 조건
- [[Qwen3.8-27B-Uncensored-Aggressive-MTP-GGUF]] — 같은 원본 GGUF 비교군
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF · https://arxiv.org/abs/2611.26157
- 검증: 볼트 HF API(2026-11-30) dl30 43,939 · ♥324 · 생성/수정일 일치. 카드 벤치 표는 수집기 11-29 판독 인용(자기신고)
- 신뢰도: ⭐⭐⭐ (수치 자기신고 · 한계 명시 양성 / 독립 재현 0)

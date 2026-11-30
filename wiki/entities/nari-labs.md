---
title: nari-labs
type: entity
domain: local-llm
tags: [local-llm, korea, tts, quantization, hf-org]
created: 2026-11-30
updated: 2026-11-30
sources: [Qwen3.8-27B-NariQ-GGUF.md]
reliability: medium
---

# nari-labs (나리랩스)

> [!insight] 핵심 인사이트 — **TTS로 시작해 에이전트 양자화로 옆으로 확장한 한국 조직**
> HF 조직 실측(2026-11-30): **모델 5개** — Dia TTS 계열 4종 + [[Qwen3.8-27B-NariQ-GGUF]] 1종. Dia-1.6B는 ♥**2,942**로 조직 전체에서 압도적(다른 모델은 ♥28~324) — **TTS 계열이 간판이고, NariQ 양자화(♥324 · dl30 43,939)는 최근 확장선**.
> 🎯 **TTS 회사가 코딩 에이전트 트레이스 보정 PTQ(트렐리스 코드)를 택했다** — 음성 파이프라인에서 온디바이스 추론 요구가 양자화 기술로 이어진 것으로 추정(동기는 미검증). 기술 보고서(arXiv 2611.26157)까지 내는 방법론형 접근.

## 관련 소스
- [[Qwen3.8-27B-NariQ-GGUF]] — 트렐리스 코드 PTQ 3비트 10GB (dl30 43,939 · ♥324) *(2026-11-30 신규)*
- Dia-1.6B / Dia2 계열 — TTS 간판 (♥2,942 · 볼트 소스 미보유)

## 관련 페이지
- [[Qwen]] — 양자화 원본 계열
- [[원본-파생-역전]] — n번째 GGUF 아닌 "신규 기법" 판정 사례
- [[local-llm]]

## 원본
- 조직: HF `nari-labs` (5모델 실측 · 2026-11-30). 법인 상세 · 설립 연혁은 볼트 미검증
- 신뢰도: ⭐⭐ (HF 조직 실측 기반 · Dia TTS는 볼트 소스 미보유)

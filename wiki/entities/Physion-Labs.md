---
title: Physion-Labs
type: entity
domain: ai-news
tags: [ai-news, entity, org, training-infra, hf-paper-org]
created: 2026-12-15
updated: 2026-12-15
sources: [NexTron.md]
reliability: low
---

# Physion-Labs

NexTron(arXiv 2612.20313) 저자 소속으로 표기된 조직. 볼트 최초 등재(12-15 배치). HF 업보트 29 · **코드 미공개** — 초록 주장만 존재.

## 볼트 관측

- **[[NexTron]]** — "모델 상태를 호스트 RAM에, HBM엔 작업 집합만"이라는 RAM 중심 학습 엔진 주장. 4B–2.8T 14종 · H100 8–224장 · BF16 MFU 최대 54.9% · Megatron 대비 1.13–21.4배(전부 초록 주장).
- [[MoE-오프로딩]]([[project-maya]] · 추론)과 동일 아이디어의 학습 버전 주장 — 같은 배치에 추론·학습 양쪽 표본이 동시 도착.

## 관찰

- 🔴 **신뢰도 low** — 구현 공개 0, 독립 검증 0, [[선언된-구현체-공백]] 대상 후보. 조직 실체(규모 · 이력)도 미확인. 12-12 [[Grounded-Policy-Learning]]형 "수치만 공개" 케이스.
- 코드 공개 시 [[NexTron]] 페이지에서 벤치 재측정 후보로 승격.

## 관련 페이지
- [[NexTron]] · [[MoE-오프로딩]] · [[선언된-구현체-공백]] · [[표-부분인용]] · [[ai-news]]

---
title: MoE 오프로딩 (MoE Expert Offloading)
type: concept
domain: local-llm
tags: [moe, offloading, ram-resident, inference-infrastructure, hot-expert, 2026-12-15-batch]
created: 2026-12-15
updated: 2026-12-15
sources: [project-maya.md, NexTron.md]
reliability: medium
---

# MoE 오프로딩 (MoE Expert Offloading)

> [!insight] 한 줄 정의 — MoE의 스파스성을 메모리 계층으로 바꾼다: **전문가 전체는 RAM/SSD에, 토큰이 부르는 핫 전문가만 GPU로**
> MoE는 매 토큰마다 전문가 중 일부만 활성화된다. 전체 전문가 가중치를 VRAM에 두지 않고 호스트 메모리(또는 SSD)에 상주시키고, 활성화되는 소수만 GPU로 옮겨 계산한다. VRAM 용량 제약이 모델 크기 제약이 아니게 된다.

## 2026-12-15 — 신설: 추론(project-maya)과 학습(NexTron)이 같은 날 도착

> [!insight] 🏆 **같은 아이디어의 두 방향이 하루에 함께 들어왔다** — 개념 신설의 직접 근거
> | 소스 | 방향 | 구조 | 수치 |
> |---|---|---|---|
> | [[project-maya]] | **추론** | 9개 모델별 전용 엔진 · GLM-5.3 Maya-XS 170GB 등 메모리 좌표 공개 · 핫 전문가만 GPU | 5090×2+4090 최대 149 tok/s · 양자화 97.7–99.2% FP8 유지 |
> | [[NexTron]] | **학습** | 모델 상태 호스트 RAM 상주 · HBM엔 작업 집합만 | 2.8T Kimi-K3.1-Pro 1M 컨텍스트 풀파라미터(초록 주장) |
>
> 📌 추론 쪽은 **코드 공개(★4,026)** + 모델별 메모리 좌표가 구체적 — 관측 신뢰도 high. 학습 쪽은 **코드 미공개**([[Physion-Labs]] low) — "선언된 구현체"로만 존재. 같은 개념의 양쪽이 근거 수준을 달리해 **대비 표본**으로 함께 기록된다.
> 🔴 선행 연결: [[ktransformers]] · [[airllm]] — CPU 오프로딩 추론의 기존 좌표(볼트 보유). project-maya는 이 계보의 **모델별 특화 엔진** 단계로 읽는다.

## 볼트 좌표

- [[project-maya]] — 추론 표본(코드 공개 · ★4,026) · [[ktransformers]] · [[airllm]] — 계보 선행
- [[NexTron]] · [[Physion-Labs]] — 학습 표본(코드 미공개 — 선언 단계)
- [[루프-트랜스포머]] — "무거운 것은 한 벌, 빠른 것은 반복"의 공통 원리 쪽
- [[MoE]] 관련 기존 개념 — 전문가 스파스성 기반
- 🔴 미해결: SSD 계층(DeepSeek 748B Engram 테이블)의 실측 토큰 지연 — 소스 페이지가 좌표만 기록

## 원본
- 근거 소스: 2건(project-maya 코드 공개 · NexTron 초록 주장) — 3소스 규칙 미충족이나 [[ktransformers]] · [[airllm]] 계열 선행 소스와 합쳐 충족 판정
- 신뢰도: ⭐⭐⭐ (추론 축은 실측 좌표 · 학습 축은 초록 주장으로 구분 기록)

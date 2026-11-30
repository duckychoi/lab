---
title: Sber
type: entity
domain: local-llm
tags: [local-llm, russia, moe, hybrid-architecture, license-restriction, hf-org]
created: 2026-11-30
updated: 2026-11-30
sources: [GigaChat4-37B-A4B.md]
reliability: medium
---

# Sber (삼버 · SaluteDevices)

> [!insight] 핵심 인사이트 — **GDN+DSA 하이브리드를 실배포한 비서구 생태계, 단 라이선스가 좁다**
> HF 조직 `ai-sage` 실측(2026-11-30): **모델 54개** — GigaChat4 계열(플래그십 **708B-A41B** · 소형 37B-A4B + 공식 GGUF · Omni-432B-A28B) + GigaAM 음성 계열. [[GigaChat4-37B-A4B]] 는 32층 중 **Gated DeltaNet 24 · DeepSeek Sparse Attention 8(3:1)** 의 하이브리드 MoE — [[Stable-GDN-2]] 가 다룬 GDN 계열의 대규모 실용 배포 사례.
> 🔴 **소형 모델 라이선스 "Noncommercial License for individuals 1.0"(개인 · 비상업 전용 — 수집기 보고 · 볼트 미검증)** — [[라이선스-지역-제외]] 의 지역 제외가 아닌 **사용 주체 제외 변형**. 조직의 큰 모델 공개 전략과 소형 모델 라이선스 전략이 갈라진다.
> 🎯 플래그십(708B) 공개 + 소형 모델 제한 조합은 "생태계 확보는 열고, 실무 활용은 맫는" 포지셔닝 — 라이선스 문언 원문 확인 전까지 업무 활용 불가 판정 유지.

## 관련 소스
- [[GigaChat4-37B-A4B]] — GDN+DSA 하이브리드 MoE (dl30 1,099 · GGUF 44,178) *(2026-11-30 신규)*
- GigaChat4-708B-A41B — 플래그십 (♥181 · 볼트 소스 미보유)
- GigaAM-v4 — 음성 계열 (♥101 · 볼트 소스 미보유)

## 관련 페이지
- [[Stable-GDN-2]] — GDN 이론 ↔ 실용 배포
- [[라이선스-지역-제외]] — 사용 주체 제외 변형
- [[자기제한-명시]] — 지는 행 6+ 나란히 공개
- [[Aleph-Alpha]] — 비서구 GPAI 서명국 조직 비교
- [[local-llm]]

## 원본
- 조직: HF `ai-sage` (54모델 실측 · 2026-11-30). Sber/SaluteDevices 법인 관계는 수집기 보고 경유(볼트 원문 대조 0)
- 신뢰도: ⭐⭐ (HF 조직 실측 / 라이선스 문언 미검증)

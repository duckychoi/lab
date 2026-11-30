---
title: GigaChat4-37B-A4B — GDN+DSA 하이브리드 MoE, 비상업 개인 전용 라이선스
type: source
domain: local-llm
tags: [local-llm, moe, gated-deltanet, sparse-attention, long-context, license-restriction, sber]
created: 2026-11-30
updated: 2026-11-30
sources: []
reliability: medium
---

# GigaChat4-37B-A4B — Sber 하이브리드 아키텍처 MoE

**URL**: https://huggingface.co/ai-sage/GigaChat4-37B-A4B
**지표(볼트 2026-11-30 API 실측)**: 원본(FP8) dl30 **1,099** (수집기 11-29 815 → +284) · 좋아요 **163** (139 → +24) · **공식 GGUF** dl30 **44,178** (33,384 → +10,794) · GGUF 좋아요 175 · 🔴 **라이선스 Noncommercial License for individuals 1.0(개인 · 비상업 전용 — 수집기 보고, 볼트 API 라이선스 필드 미반환 미검증)** · 생성 2026-11-20 · 수정 11-27 ✓

> [!insight] 핵심 인사이트 — **아키텍처 사례로는 가치, 라이선스로는 막혀 있다**
> Sber(SaluteDevices) GigaChat 4 계열 소형 모델. **32층 중 Gated DeltaNet 24 · DeepSeek Sparse Attention 8(3:1)** — 선형 주의 + 희소 주의 하이브리드. 전문가 192개 중 8개 + 공유 1개 활성. 컨텍스트 32K → 128K → **1M** 단계 확장. 투기적 디코딩은 재귀 MTP(EAGLE-3식) 또는 별도 DFlash2 드래프터. 학습은 **Muon + μP 스칼링**(4B에서 튜닝한 하이퍼파라미터를 37B로 이전) + RL 전문가들의 멀티티처 온정책 증류로 **즉답 · 추론 모드를 한 체크포인트에** 통합.
> 🎯 **[[Stable-GDN-2]] 가 이론으로 다룬 GDN 계열의 대규모 실용 배포 사례** — 3:1 혼합 비율 데이터 포인트는 하이브리드 아키텍처 설계 참고로 희귀하다.

> [!warning] 지는 행 다수 — 카드가 열위를 나란히 공개한 사례 ([[자기제한-명시]] 양성 · 11-28 추세 계속)
> **카드 표(자기신고 · 비교군 Qwen3.5-35B-A3B · Qwen3.6-35B-A3B)**: LiveCodeBench v6 **85.00**(Qwen3.6 65.00) · SWE-bench Verified 70.80(67.80) · GraphWalks 63.00(46.00) · JSONSchemaBench 96.00.
> **지는 행**: Terminal-Bench 2.1 **39.33 < 49.40** · NL2Repo 평균 **14.89 < 30.30** · GPQA Diamond **70.00 < 85.00** · AA-LCR **54.00 < 66.00**(1M 컨텍스트 모델인데 장문 추론에서 짐) · τ²-Bench 73.00 < 80.00 · SkillsBench(스킬 사용) 23.80 < 35.00. 두 번째 에이전트 표(즉답 모드 추정)에선 BFCL 49.00 < 57.80 · τ²-Bench 60.00 < 78.50 — 격차 확대.

## 도메인별 추출 (local-llm)

- **실용성 판단**: NO (업무 파이프라인) — 🔴 **비상업 · 개인 한정 라이선스**([[라이선스-지역-제외]] 계열 — pi-H3 전례와 같은 축, 지역 제외 아닌 사용 주체 제외 변형).
- **아키텍처 가치**: GDN 24 + DSA 8의 **층별 혼합 비율**, MTP 재귀 드래프터, Muon+μP 스케일 이전 — 후속 모델 설계 비교 좌표로 남는다.
- **허와 실**: 코딩(LiveCodeBench 85.00)은 실제로 강하나 **에이전트 실무(Terminal-Bench · NL2Repo · τ²)와 장문 추론(AA-LCR · GPQA)은 현행 Qwen 35B급에 전면 열위**. 비교군이 Qwen3.8 세대가 아니고 37B 전용 기술 보고서는 미공개 — 이긴 표의 의미도 한정.
- **6개월 영향력**: GDN+DSA 하이브리드가 서구 외 생태계(Sber)에서 실배포됐다는 점 — 하이브리드 아키텍처의 다변화 관측.
- **액션**: star (아키텍처 참고) — 라이선스 해소 전까지 설치 · 실험 보류.

## 관련 페이지
- [[Stable-GDN-2]] — GDN 이론 ↔ 실용 사례
- [[라이선스-지역-제외]] — 사용 주체 제외 변형 (pi-H3 계열)
- [[자기제한-명시]] — 지는 행 6+ 나란히 공개
- [[Sber]] — 소속 (🆕 엔티티)
- [[Qwen]] · [[원본-파생-역전]] — GGUF 순위/원본 URL 관행
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/ai-sage/GigaChat4-37B-A4B
- 검증: 볼트 HF API(2026-11-30) 원본 dl 1,099 · ♥163 · GGUF dl 44,178 · ♥175 · 생성/수정일 일치. 카드 표 수치는 수집기 11-29 판독 인용 · 🔴 라이선스 문언은 수집기 보고(볼트 API 라이선스 필드 미반환 — 원문 직접 확인 안 함)
- 신뢰도: ⭐⭐ (자기신고 · 비교군 구세대 · 라이선스 볼트 미검증)

---
title: Hy-MT3-30B-A3B — 102개 언어 번역 전용 MoE 3세대, 주 지표는 자체 평가기 TransRubric
type: source
domain: local-llm
tags: [local-llm, translation, moe, multilingual, localization, evaluation-tool, tencent]
created: 2026-11-30
updated: 2026-11-30
sources: []
reliability: medium
---

# Hy-MT3-30B-A3B — Tencent 102개 언어 번역 MoE 3세대

**URL**: https://huggingface.co/tencent/Hy-MT3-30B-A3B
**지표(볼트 2026-11-30 API 실측)**: 원본 dl30 **1,223** (수집기 11-29 1,039 → +184) · 원본 좋아요 **607** (수집기 209 → 🔴 **+398 대폭 드리프트** — 관측 시각 차 또는 급등 중) · **공식 GGUF** dl30 **46,197** (35,455 → +10,742) · GGUF 좋아요 **1,883** (994 → +889) · Apache-2.0 · 생성 2026-11-17 · 수정 11-27 ✓ · 기술 보고서 arXiv 2611.27673

> [!insight] 핵심 인사이트 — [[Hy-MT2-30B-A3B]] 후속 — 언어 38 → 102, 활성 3B로 비사고 플래그십급 번역
> 3세대 라인업(1.8B · 7B · 30B-A3B, 각 FP8 · GGUF 공식 제공). 카드 기준 실사용 데이터에서 **오역 −43% · 누락/첨가 −74% · 지시 위반 −40%**(Hy-MT2 대비). 게임 현지화(Honor of Kings 팀 데이터 · 플레이스홀더 · 리치텍스트 오류)와 OCR 연계 이미지 번역 최적화. **번역 평가 도구 TransRubric 동시 공개.**
> 🎯 **[[측정도구-먼저-반증]] 이중 사례** — 자기 평가기를 오픈으로 공개한 것은 투명성 양성이지만, **주 지표 TransRubric이 텐센트 자체 평가기(자기 채점 구조)** 라는 이해충돌이 같은 문장에 있다. 외부 지표(FLORES-200 GEMBA)에서는 Qwen3.8-Max 비사고 모드에 지는 행도 함께 기재.

> [!warning] 지는 행 + 평가 구조 경고
> **보고서 본문 표 2 (TransRubric/GEMBA 0–100 — 카드 결과는 이미지라 본문 표에서 확인)**: 일반 번역 평균 TransRubric Hy-MT3-30B-A3B **88.50** vs 비사고 Qwen3.8-Max 88.02 · DeepSeek-V4.1-Flash 84.27 · FLORES-200 33개 언어 94.06/90.72.
> **지는 행**: **사고 모드 모델에는 전부 짐** — DeepSeek-V4.1-Flash(T) 94.09 · GPT-6.1-Sol(T) 92.08 · Qwen3.8-Max(T) 91.45 · Gemini-4-Argon(T) 89.92. 비사고 Qwen3.8-Max에도 FLORES 33개 GEMBA 91.51 > 90.72 · 저자원 GEMBA 92.12 > 91.37.
> ⚠️ **최대 컨텍스트 8,192** — 긴 문서 일괄 번역에는 제약.

## 도메인별 추출 (local-llm)

- **실용성 판단**: 조건부 YES — **활성 3B MoE**로 비사고 플래그십급 번역. 30B-A3B는 다중 GPU, 1.8B/7B는 단일 GPU 권.
- **Hermes 적용**: **쇼츠 자막 다국어화 로컬 처리 후보** — 짧은 텍스트 조각은 8,192 컨텍스트 제약 영향 없음. 이미지 번역(OCR 연계)은 쇼츠 썸네일 현지화와 접점.
- **트레이드오프**: 활성 3B 저비용 ↔ 품질 최상위는 사고 모드 API가 여전히 위(94.09 vs 88.50). 게임 현지화 특화 기능(플레이스홀더 · 리치텍스트)은 범용 모델에 없는 차별점.
- **원본-파생**: **순위는 공식 GGUF(46,197)로, URL은 원본** — Kolibri 선례 적용([[원본-파생-역전]] 역방향 활용 관행).
- **신뢰도**: ⭐⭐ 카드 결과 이미지 → 본문 표 수집기 판독 인용 · TransRubric 자체 평가기 · Apache-2.0.

## 관련 페이지
- [[Hy-MT2-30B-A3B]] — 전세대 (갱신)
- [[Tencent]] — 소속
- [[측정도구-먼저-반증]] — TransRubric 자체 평가기 공개+이해충돌
- [[원본-파생-역전]] — GGUF 순위/원본 URL 관행
- [[Qwen]] · [[DeepSeek-V4.1-Flash]] — 비교군
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/tencent/Hy-MT3-30B-A3B · https://arxiv.org/abs/2611.27673
- 검증: 볼트 HF API(2026-11-30) 원본 dl 1,223 · ♥607 · GGUF dl 46,197 · ♥1,883 · 생성/수정일 일치. 본문 표 2 수치는 수집기 11-29 판독 인용
- 신뢰도: ⭐⭐ (자체 평가기 주 지표 · 사고 모드에 전패 명시 / 독립 재현 0)

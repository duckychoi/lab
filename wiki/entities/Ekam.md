---
title: Ekam
type: entity
domain: local-llm
tags: [entity, company, tts, on-device, speech]
created: 2026-12-08
updated: 2026-12-08
sources: [Libra-TTS.md]
reliability: medium
---

# Ekam

TTS 특화 조직. HF 조직 `Ekam`. 볼트 최초 등재(12-08 배치).

## 볼트 관측 (HF API 실측 2026-12-08)

- **[[Libra-TTS]]** (12-08 · dl30 6,013 · ♥344 — 볼트 실측 수집기 값 정확 일치 · Apache-2.0 · 비게이트 · 생성 2026-11-19) — 16개 언어·8음성 0.3B TTS. base_model Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice에서 **증류**(SVD 초기화 + 9,000시간+ 교사 음성 + 마지막 GRPO 강화학습 — 10개 언어 평균 오류 1.93%→1.77%). 🏆 **한국어 포함**(WER 2.08% vs 교사 1.7B 4.87%) · 맥북 M5 Max(MLX) 7.7배 실시간 · 메모리 2.0GB.

## 관찰

- ⚖️ 벤치 전부 제작자 자체 측정(문장당 1회 낭독 · ASR 기반 WER) — 자연스러움 평가 없음. 영·중·일은 교사 모델이 더 낮음을 카드가 병기([[자기제한-명시]] 긍정).
- 배포 위생: PyPI 미배포(GitHub zip 설치) · 음성 복제 기능 없음(고정 8음성).
- ⚖️ [[원본-파생-역전]] 판정: base가 Qwen3-TTS인 증류 모델(양자화·파인튜닝이 아니라 구조가 다른 0.3B) → **독립 모델** — 수집기 판정 동의.

## 관련 페이지
- [[Libra-TTS]] · [[Qwen]] (교사 모델) · [[원본-파생-역전]] · [[자기제한-명시]] · [[local-llm]]

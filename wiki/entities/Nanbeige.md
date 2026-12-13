---
title: Nanbeige — 3B 에이전트 모델 계열을 반복 발행하는 HF 조직 (OPD 제품 적용)
type: entity
domain: local-llm
tags: [entity, huggingface, organization, slm, 3b, agentic-llm, on-policy-distillation, china]
created: 2026-12-13
updated: 2026-12-13
sources: [Nanbeige4.3-3B.md, Nanbeige4.2-3B.md]
reliability: medium
---

# Nanbeige

**HF 조직**: https://huggingface.co/Nanbeige — **모델 23개**(볼트 API 12-13 실측) · 벤치 수치는 전부 자사 측정

> [!insight] 핵심 — **3B 규모 에이전트 모델을 세대 교체로 반복 발행하고, 증류(33B 교사)로 격차를 좁히는 조직**
> 계보(HF API dl30/♥): [[Nanbeige4.2-3B]] 11,454/863(07-26 수록) → **[[Nanbeige4.3-3B]] 8,899/**♥**1,216**(12-08 생성 — dl 최하위인데 ♥ 조직 최고) · 교사 [[Nanbeige4.3-33B]] 12,460/1,029 · 전세대 4.1-3B 10,933/1,063. 이 외 Thinking 스냅샷(2510·2511) · CoSineVerifier-Tool-4B · **공식 GGUF 89,357**(원본의 10.05배 — [[원본-파생-역전]] 자사 변형 하위유형).
> 4.3-3B 카드가 밝힌 학습 설계: Looped Transformer(4.2 계승) + **SFT와 RL 사이 33B 교사 On-Policy Distillation**(판정자 필터링 + 토큰별 역방향-KL + 응답 가중) — 논문 계보인 [[온폴리시-증류]] 를 제품 카드에서 구현한 조직. 벤치 비교는 41개 전수 자체 측정이며 15B 패배 축(GDPval · LiveCodeBench v6)을 표에 유지.

- 📌 운영 주체(법인·소재)는 ⬜ 미확인 — 조직명·모델 구성만 기록(추측 기재 회피).

## 관련 페이지
- [[Nanbeige4.3-3B]] — 신설 트리거(12-13) · [[Nanbeige4.2-3B]] — 기존 수록(07-26)
- [[온폴리시-증류]] — 제품 카드 적용 · [[에이전트축-분기]] — 3B 에이전트 축 좌표
- [[원본-파생-역전]] — 공식 GGUF 10.05배 · [[local-llm]]

## 원본
- 확인: ✅ HF API 조직 모델 23개 · 계보 dl/♥ 전수(12-13 실측) · 🔴 법인 정보·GitHub 조직 관계 미조회
- 신뢰도: ⭐⭐⭐ (개별 모델 품질은 각 소스 페이지 참조 — 자체벤치 한정)

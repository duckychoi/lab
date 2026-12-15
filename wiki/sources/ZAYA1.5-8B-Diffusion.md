---
title: "ZAYA1.5-8B-Diffusion — AR과 같은 forward로 드래프트-검증하는 자기투기적 디퓨전 LM(디코드 2.1배)"
type: source
domain: ai-news
tags: [ai-news, hf-model, diffusion-lm, speculative-decoding, parallel-decoding, coding, self-drafting]
created: 2026-12-15
updated: 2026-12-15
sources: [https://huggingface.co/zayafoundation/ZAYA1.5-8B-Diffusion]
reliability: high
---

**모델**: zayafoundation/ZAYA1.5-8B-Diffusion · 다운로드 **1,973**(30일) · ♥**209**(볼트 API 재확인) · Apache-2.0 · 릴리스 2026-12-09 · 카드 전문 열람 · vLLM day-0(전용 이미지) · [[ZAYA1-8B]] 기존 페이지의 1.5세대

## 핵심 인사이트
> [!insight] 드래프트 모델을 따로 두는 대신 자기 자신이 드래프트를 쓴다 — 패스당 7토큰, "AR과 같은 분포 보장"
> **자기투기적(self-drafting) 디퓨전 LM**: 별도 드래프트 모델 없이 본체가 마스크 디퓨전 초안을 패스당 7토큰 생성 → **AR 검증과 같은 forward**에서 검증 — [[ZAYA1-8B]](TiDAR)의 "AR과 동일 분포 보장"을 스스로 드래프트하는 구조로 확장. 드래프트 헤드 0.67B 포함 총 9.5B 체크포인트(본체 8.8B 총 · 1.3B 활성). 수치(카드): 디코드 **최대 2.1배**(128 동시 1.4배) · B200 단일 시퀀스 **1,215 tok/s** · 128 동시 **25,468 tok/s** · 수락률 신규 텍스트 ~2.6 → 반복 ~5 → 장기 반복 ~7(최대 8). 구조: 40층 CCA + top-1 MoE(16 experts/층 1 활성) · 128K 컨텍스트 · KV 40KiB/토큰. 품질: SWE-bench Verified **61.1%** · 16개 평가 평균 **49.5%** = Nemotron 3.5 Lightning 동급(**1/3 크기**). 학습 레시피: TiDAR 체크포인트 계속 사전학습 → 에이전트 미드트레이닝 → AR 모드 RL. [[자기투기-디퓨전]] 신설 — [[루프-트랜스포머]](ACE-Music · Inkling)과 함께 "가중치를 다시 방문하는 구조" 3종 세트 중 디코딩 쪽 표본.

> [!note] 실용성 좌표
> vLLM 전용 이미지로 Blackwell · H200 · DGX Spark · MI355X day-0 지원. 한계 카드도 정직: HF Transformers는 **AR 디코딩만**(속도 향상 없음) · 장컨텍스트 최약(AA-LCR 57.7) · 텍스트 전용. [[에이전트-병렬디코드]] 계열의 실측 좌표 갱신.

> [!warning] vLLM 전용 이미지 필요
> 표준 vLLM 설치로는 안 되고 zaya 전용 이미지 필요(카드 명시). 디퓨전 LM의 서빙 인프라가 아직 메인라인에 없다는 신호 — [[선언된-구현체-공백]] 아님(이미지 공개)이지만 배포 마찰은 실재.

## 도메인별 추출
- **신뢰도**: dl30 1,973 · ♥209(6일차) · Apache-2.0 · 카드 전문 열람 · 수락률·B200 수치 상세 공개(자사 측정).
- **구조 좌표**: 8.8B 총/1.3B 활성 + 드래프트 헤드 0.67B — 활성이 작아 서빙 단가가 낮은 축.
- **품질 좌표**: SWE-bench Verified 61.1% — 코딩 에이전트 벤치에서 8B급으로 유효 구간 진입 주장.
- **즉시 활용**: 조건부 — vLLM zaya 이미지로 스모크 가능(GPU 필요), HF만으로는 속도 이득 0.
- **6개월 영향**: "드래프트 모델 쌍" 패러다임을 자기투기로 대체할 수 있는지 — 수락률 2.6→7의 반복 의존성이 실전 분포에서 재현되는지.
- **액션**: [[ZAYA1-8B]] 페이지에 1.5 링크·좌표 갱신.

## 관련 페이지
- [[ZAYA1-8B]] — 1세대(TiDAR) 기존 페이지
- [[자기투기-디퓨전]] — 신설 개념
- [[루프-트랜스포머]] — 같은 배치 재방문 구조 3종(ACE-Music · Inkling · ZAYA1.5)
- [[에이전트-병렬디코드]] · [[MoE-오프로딩]] — 서빙/디코딩 인프라 축

## 원본
- 출처: https://huggingface.co/zayafoundation/ZAYA1.5-8B-Diffusion
- 신뢰도: ⭐⭐⭐ (카드 전문 열람 · Apache-2.0 · 한계 자인 — 수치는 자사 측정)

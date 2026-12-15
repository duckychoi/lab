---
title: "NexTron — 모델 상태를 RAM에, HBM엔 작업 집합만(RAM 중심 학습 엔진)"
type: source
domain: ai-news
tags: [ai-news, hf-paper, training-infra, ram-centric, mfu, moe, gpu-agnostic]
created: 2026-12-15
updated: 2026-12-15
sources: [https://huggingface.co/papers/2612.20313]
reliability: low
---

**논문**: NexTron: Next-Generation Training Engine for Frontier Models · arXiv 2612.20313 · HF 업보트 **29**(볼트 API 재확인) · Physion Labs · **코드 링크 없음** · HF API 초록 열람

## 핵심 인사이트
> [!insight] 학습 병목을 "GPU 메모리 용량"에서 떼어낸다는 주장 — 배치 축(재방문)의 학습 버전
> 모델 상태를 **호스트 RAM에 상주**시키고 GPU HBM엔 작업 집합만 — "모델 규모와 학습 효율이 GPU 메모리에 종속되는" 전통 의존을 깬다는 패러다임(초록). GPU 벤더 무관. 수치(초록 주장): 4B–2.8T 모델 14종 · H100 8–224장에서 BF16 MFU 최대 **54.9%** · MoE 사전학습 224 GPU에서 선형 대비 **97.5%** 처리량 · **2.8T Kimi-K3.1-Pro를 100만 토큰 컨텍스트로 풀파라미터 학습**. 비교: Megatron Bridge 대비 GPU당 **1.13–6.6배**, Megatron Core·DeepSpeed ZeRO-3 대비 **3.35–21.4배**, MI325X×8 MFU 45.6%(ROCm+Megatron 대비 최대 4.44배), GRPO 처리량 veRL·Miles 대비 1.3–3.3배. 🏆 볼트 관점: 추론의 [[MoE-오프로딩]](project-maya — 핫 전문가만 GPU)과 **동일 아이디어의 학습 버전** — 같은 배치에 추론·학습 양쪽 표본이 동시 도착. 비교 배수의 분모가 "선형"("linear scaling" 기준)이라는 점은 [[표-부분인용]] 기준선 축 체크 대상.

> [!warning] 코드 미공개 — 허와 실 판정 불가
> 전부 초록 주장. "선형 대비 97.5%"의 선형 기준 정의 · MFU 측정 조건 · Megatron 비교의 하이퍼파라미터 매칭 여부 전부 확인 불가. 12-12 [[Grounded-Policy-Learning]]형 "수치만 공개, 구현 부재" 케이스 — [[선언된-구현체-공백]] 대상 후보. 신뢰도 low로 기록.

## 도메인별 추출
- **신뢰도**: HF 업보트 29 · 코드 미공개 · 초록 열람. 전부 자사 주장 — 독립 검증 0.
- **즉시 활용**: NO — 구현 없음. 관측 전용.
- **6개월 영향**: 실재라면 학습 클러스터 경제학이 바뀐다(HBM 용량이 아닌 RAM 대역폭이 척도). 단 "초록 주장 → 구현 공개 → 독립 재현" 3단을 다 통과해야.
- **대체 관계**: Megatron 계열 · DeepSpeed ZeRO · veRL — 전부 학습 인프라 표준.
- **허와 실**: "GPU 벤더 무관"은 ROCm 수치로 일부 뒷받침. 21.4배 최댓값은 [[표-부분인용]] "up to" 상한형 — 분모 확인 필요.
- **액션**: 코드 공개 감시(구현 공개 시 벤치 재측정 후보).

## 관련 페이지
- [[MoE-오프로딩]] · [[project-maya]] — 동일 아이디어의 추론 버전(같은 배치)
- [[표-부분인용]] · [[선언된-구현체-공백]] — 판정 체계 적용 대상
- [[DeepGEMM]] · [[vllm-ascend]] — 학습/추론 인프라 계열
- [[Physion-Labs]] — 신설 엔티티

## 원본
- 출처: https://huggingface.co/papers/2612.20313
- 신뢰도: ⭐ (HF 업보트 29 · 코드 미공개 · 전부 초록 주장)

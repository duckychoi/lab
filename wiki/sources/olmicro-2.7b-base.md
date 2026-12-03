---
title: "olmicro-2.7b-base — Ai2 완전 공개 Gated DeltaNet 하이브리드 2.7B 베이스"
type: source
domain: local-llm
tags: [local-llm, base-model, linear-attention, gated-deltanet, hybrid, open-science, checkpoints, allenai]
created: 2026-12-03
updated: 2026-12-03
sources: [https://huggingface.co/allenai/olmicro-2.7b-base]
reliability: high
---

**모델**: https://huggingface.co/allenai/olmicro-2.7b-base · dl30 **10,640**(누적 동일 — 볼트 API 일치) · ♥47 · trendingScore 46 · Apache-2.0 · **2.69B**(safetensors 2,688,613,632 BF16 — 볼트 API 일치) · **생성 11-15 · 수정 11-30(최종 stage-3 체크포인트 + 카드 = 트리거)** · 코드 https://github.com/allenai/olmicro (★272) · 기술보고서 https://allenai.org/papers/olmicro (PDF 65쪽)

## 핵심 인사이트
> [!insight] 어텐션 4:1 하이브리드 + 638개 중간 체크포인트 — "학습 과정 자체"를 자산으로 공개
> Ai2의 275M–2.7B 5종 연구용 스위트 중 최대. **위치 인코딩 없음** · 64K 컨텍스트 · Gated DeltaNet(선형 어텐션):어텐션 **4:1** 하이브리드. **비임베딩 파라미터당 2,000 토큰**(친칠라 최적의 약 100배) 사전학습 5.27T + 미드트레이닝 100B + 장문 확장 100B, Dolma 3 데이터 전량 공개, **단계별 중간 체크포인트 638개를 브랜치로 + 옵티마이저 상태까지 버킷 제공** — 모델이 아니라 "학습 동역학 연구 기반"을 파는 공개.

> [!warning] 지는 행 — 동급 크기 경쟁 모델에 실사용 성능은 못 미친다
> **논문 표 16(베이스 5개 클러스터 평균)**: Olmicro 2.7B **56.6** vs Qwen3.5 2B 54.8 · Gemma 4 E2B 46.0 · **SmolLM3 3B 56.9** · Instella 3B 48.5. **지는 행**: 더 작은 **Qwen3 1.7B 58.2 > 56.6**(단 36T 토큰 vs 5.27T — 토큰 6.8배), Qwen2.5 3B 60.8 · Falcon-H1 3B 63.5, 코드 클러스터 27.2 < Qwen3 1.7B 37.8, LeetCode 7.3 vs 23.5. ✅ **논문이 "독해(DROP · SQuAD)에 가장 강하고 수학에 가장 약하다, 코드는 LeetCode · HumanEval에서 가장 뒤처진다"를 스스로 명시**([[자기제한-명시]] 긍정). **표 17**: ARC 87.3 · MMLU 인문 68.1 · DROP 64.0 · SQuAD 91.1 · GSM8K 66.5 · HumanEval 36.3. 카드의 안전성 표는 "안전 튜닝 없는 베이스라 배포 안전성 지표가 아님" 명시.

## 도메인별 추출 (local-llm)
- **실용성 판단**: 실배포 목적이 아니라 **연구 기반** — 실사용은 동급 Qwen3에 못 미침(1.7B에게도 짐). `flash-linear-attention` 없으면 느린 PyTorch 경로.
- **메모리 아키텍처**: 선형 어텐션(Gated DeltaNet) = **고정 크기 상태로 과거를 압축**하는 축 — [[에이전트-메모리-레이어]] 의 상태 압축 연구와 같은 방향(64K 컨텍스트 · 위치 인코딩 부재).
- **트레이드오프**: 토큰 효율(5.27T로 56.6) — 같은 점수를 Qwen3.5 2B는 더 적은 토큰으로, Qwen3 1.7B는 더 많은 토큰으로 넘어선다. 데이터-파라미터 비율 스케일링의 실측 데이터.
- **오픈소스 구현체**: 전부 공개(데이터 · 코드 · 체크포인트 638 · 옵티마이저 상태) — 오픈 사이언스 기준점.

## 관련 페이지
- [[Allen Institute for AI (AI2)]] · [[자기제한-명시]] — 약점 명시 긍정(독해 강/수학·코드 약)
- [[에이전트-메모리-레이어]] — 선형 어텐션 고정 상태 = 상태 압축 축
- [[DriveBlox]] — 같은 배치 인스턴스 KV 캐시와의 구조적 대응(상태 재사용)

## 원본
- 출처: https://huggingface.co/allenai/olmicro-2.7b-base
- 확인 범위: HF models API(dl 10,640 · ♥47 · trending 46 · safetensors 2,688,613,632 · 생성/수정일 전부 일치) · 기술보고서 표 16·17 및 자기 한계 서술(수집기 12-03 판독) · GitHub ★272 실측 · **실행 0**
- 신뢰도: ⭐⭐⭐ (Apache-2.0 · 데이터·체크포인트 전량 공개 · 약점 자인 · 65쪽 보고서)

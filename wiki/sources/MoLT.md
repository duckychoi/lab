---
title: MoLT — KV를 루프 간 메모리로 재사용하는 루프 트랜스포머
type: source
domain: local-llm
tags: [local-llm, looped-transformer, kv-cache, moe, pretraining-efficiency, weight-sharing]
created: 2026-11-30
updated: 2026-11-30
sources: []
reliability: medium
---

# MoLT (Mixture-of-Loops Transformer) — 루프 간 메모리를 KV로 바꾼 설계

**URL**: https://huggingface.co/papers/2611.34923 (arXiv 2611.34923)
**지표(볼트 2026-11-30 API 실측)**: 업보트 **86** (수집기 11-29 78 → +8) · 소속 **ByteDance Seed** · 저자 6명 · githubRepo `hustvl/MoLT` ★ **145** (수집기 114 → +31) · 레포 라이선스 미확인

> [!insight] 핵심 인사이트 — **루프 트랜스포머의 "루프 사이 무엇을 넘길지"를 KV 메모리로 답했다**
> MoLT-KV는 매 루프를 임베딩에서 다시 시작하고 **이전 루프의 KV를 앞 위치에서만 읽어** 같은 위치의 루프 간 의존을 없앤다 → 같은 위치 의존이 사라지면 **루프 1회 순회 디코딩(MoL)** 이 가능해진다. U-MoLT는 메모리 구성과 예측을 분리해 쓰지 않는 디코더 순회를 건너뛴다.
> 🎯 [[SenseNova-Loop-9B-GGUF]] · [[Inkling-2-Mini-GGUF]] 의 루프형(가중치 공유) 계열에서 **"재사용하는 상태"가 은닉 상태가 아니라 KV 캐시로 바뀐 변형** — [[파라미터-다중표기]] 의 루프 환산 축과 직접 접속한다.

> [!warning] 데이터의 한계를 본문이 명시한 사례 — 그러나 볼트는 판독을 재현하지 못했다
> **본문 표 4·5 (400B 토큰, OLMo3 대비)**: 평균 정확도 700M 56.6 → **59.1** · 1.5B 61.2 → 62.6 · 3B MoE(활성 660M) 60.1 → 62.2 · 10 도메인 PPL 전부 개선(MoE 평균 13.99 → 13.24). 700M에서 OLMo3의 400B 토큰 CE를 **232.8B 토큰(1.7×)** 으로 도달.
> **지는 행**: 700M에서 U-MoLT가 형제 변형 MoLT-R(59.2 · PPL 14.84)보다 약간 낮음 · 1.5B ARC-E 74.2 동률.
> **표 7 (H20 · 배치 1)**: 순수 MoL 디코딩은 프롬프트를 순차 처리해 **4,096 토큰 프롬프트에서 MoLT-KV 73.84s · U-MoLT 47.18s vs OLMo3 1.00s** — *"OLMo3와 같은 지연(996.6 vs 1,000.6 ms)"* 은 **MoL-Hybrid-2 + S 크기(~113M) 조건에서만.** 📌 **"같은 지연"의 분모를 표 밖에서 찾아야 하는 구조** — [[복합지표-분해]].
> 표 8 Qwen3.5-0.8B 100B 토큰 지속 사전학습: 평균 CE 2.496 → 2.480(−0.016) — 개선 폭 작음.

## 도메인별 추출 (local-llm)

- **실용성 판단**: 조건부 — 소형(700M–3B) 사전학습 효율 연구 단계. **대형 모델 · 실서빙 지연 근거는 아직 없다.** 순수 MoL은 긴 프롬프트에서 47–74초라 실서빙 불가, 하이브리드 변형이 전제.
- **메모리 아키텍처**: RAG/외부DB가 아니라 **모델 내부 메모리**(루프 간 KV 재사용) — [[agent-memory]] 와는 다른 층. KV를 "위치 마스크"로 읽는 방식은 [[Loom-Attention]] 계열 구조 개선과 같은 축.
- **트레이드오프**: 학습 효율 1.7× ↔ 디코딩 지연(순수 MoL) — 변형별로 어디를 잃는지가 표에 나뉘어 있다.
- **오픈소스 구현체**: `hustvl/MoLT` ★145 (HUST-VL 연구 그룹 — ByteDance Seed 협업). 체크포인트 공개 범위 미확인.
- **Hermes 적용**: NO — 사전학습 레시피라 기존 체크포인트에 적용 불가.

## 관련 페이지
- [[파라미터-다중표기]] — 루프 환산 축
- [[latent-MoE]] · [[Loom-Attention]] — 구조 개선 비교군
- [[ByteDance]] — 소속 (갱신)
- [[복합지표-분해]] — "같은 지연"의 분모(113M 조건)
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/papers/2611.34923 · https://github.com/hustvl/MoLT
- 검증: 볼트 HF papers API(2026-11-30) 업보트 86 · githubRepo 일치 · GitHub API ★145. ⚠️ arXiv HTML 없음 — **본문 수치는 수집기 PDF 판독 인용**(볼트 재현 0)
- 신뢰도: ⭐⭐ (업보트 86 · ★145 급성장 · 수치 출처 명시 표 4·5·7·8 / 볼트 직접 판독 없음)

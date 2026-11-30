---
title: DyLoMo-DiT — 활성 파라미터 1/10 주장의 분모는 총량 15.48B
type: source
domain: ai-news
tags: [ai-news, dit, moe, looped-layers, image-generation, compute-allocation, parameter-accounting]
created: 2026-11-30
updated: 2026-11-30
sources: []
reliability: medium
---

# DyLoMo-DiT — 루프 공유 층 + MoE 확산 트랜스포머

**URL**: https://huggingface.co/papers/2611.30844 (arXiv 2611.30844)
**지표(볼트 2026-11-30 API 실측)**: 업보트 **77** (수집기 11-29 76 → +1) · 소속 표기 없음 · 저자 4명 · githubRepo `OneBoxCream/DyLoMo-DiT` ★ **81** (수집기 63 → +18) · Apache-2.0

> [!insight] 핵심 인사이트 — **같은 예산에서 품질을 올리는 아키텍처 레시피, 단 "1/10"의 분모를 확인하라**
> DiT 중간 층을 가중치 공유 루프로 반복 적용 + 희소 전문가(MoE)로 파라미터를 토큰별 배분 + **저노이즈 단계(t<500) 3패스 · 고노이즈 단계 1패스**로 연산을 동적 배분.
> **본문 표 2 (ImageNet-256 · 400k step · 동일 총 파라미터 · 연산)**: FID B 21.19 → **18.82**(−11%) · L 7.42 → 6.41(−14%) · XL 5.57 → **4.22**(−24%) — 루프 없는 같은 레시피가 개선분의 일부(−6~−10%)를 차지. XL 1.6M step FID 2.18 < DiT-XL/2 7M step 보고치 2.27. 표 3: DiT-MoE 대비 −36~−56%.
> **표 5 (GenEval)**: 0.714 vs FLUX.1-schnell 0.673 · FLUX.1-dev 0.671 · Sana-1.6B 0.632 — 순전파 연산 **8,333 GMAC(FLUX의 22~24%)**.

> [!warning] 🔴 초록의 "1/10"은 활성 파라미터다 — [[파라미터-다중표기]] 의 분모 선택 사례
> 초록은 **"활성 파라미터 1/10 미만(1.05B vs 12B)"** 을 강조하지만 **총 파라미터는 15.48B로 FLUX.1(12B)보다 크다** — 저장 · 메모리 부담은 오히려 더 큼.
> 📌 볼트 규칙 1("속도는 활성 × 루프", "적재는 총량")의 정확한 실전 예: **추론 연산은 22~24%지만 GPU에 올라가는 것은 15.48B다.**
> **지는 행**: 표 2 재현율 B 0.551 < DiT 0.553 · 무루프 0.555, L 0.526 < 0.527 · 0.531(L sFID 4.50 > 무루프 4.48) — 재현율은 개선되지 않음. 비교 대상 T2I가 FLUX.1 · SDXL 세대이며 지표가 GenEval 하나뿐.

## 도메인별 추출 (ai-news)

- **신뢰도**: ⭐⭐ 업보트 77 · ★81 · Apache-2.0 · **본문 표 수치는 수집기 판독 인용**(볼트 재현 0) · 소속 표기 없음
- **즉시 활용**: NO — 바로 쓸 체크포인트보다 **설계 참고**. 체크포인트 공개 범위 미확인.
- **6개월 영향력**: "노이즈 단계별 패스 수"는 영상 생성 DiT에 그대로 이식 가능한 아이디어 — 비디오 DiT의 계산 배분 연구가 따라올 가능성([[video-saas]] 접점).
- **대체 관계**: DiT-XL/2 · DiT-MoE 계열의 연산 효율 변형. FLUX.1-schnell 과는 축이 다름(스텝 수 vs 패스 수).
- **허와 실**: FID 개선은 실재(표 2·3)하나 **"1/10 모델"은 활성 기준 서술** — 총량 기준으론 더 큰 모델이다. GenEval 단일 지표 의존.
- **액션**: star — 영상 DiT 계산 배분 설계 참고로 기억.

## 관련 페이지
- [[파라미터-다중표기]] — 활성/총량 분모 선택 (갱신)
- [[latent-MoE]] · [[MoLT]] — 루프+MoE 조합의 텍스트 쪽 형제
- [[FLUX.1-schnell]] — GenEval 비교 상대
- [[복합지표-분해]] — GenEval 단일 지표
- [[ai-news]] · [[video-saas]]

## 원본
- 출처: https://huggingface.co/papers/2611.30844 · https://github.com/OneBoxCream/DyLoMo-DiT
- 검증: 볼트 HF papers API(2026-11-30) 업보트 77 · githubRepo 일치 · GitHub API ★81 · Apache-2.0 일치. 본문 표 수치는 수집기 11-29 판독 인용(표 2·3·5)
- 신뢰도: ⭐⭐ (업보트 77 · 소속 미표기 · 볼트 직접 본문 판독 없음)

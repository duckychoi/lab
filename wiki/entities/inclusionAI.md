---
title: inclusionAI — Ling 계열 대형 오픈 MoE 조직 (RL/에이전트 · T2I · 멀티모달)
type: entity
domain: video-saas
tags: [entity, huggingface, organization, moe, multimodal, agent, t2i, design, china]
created: 2026-12-02
updated: 2026-12-13
sources: [Ming-Image-0.2-Design.md, Ling-3.2-flash.md]
reliability: medium
---

# inclusionAI

**HF 조직**: https://huggingface.co/inclusionAI — **모델 260개**(볼트 API 12-02 실측)

> [!insight] 핵심 인사이트 — Ling 계열 오픈 조직이 이미지 생성으로 축 확장
> 볼트 기존 수록은 Ling 계열 RL/에이전트 모델 쪽([[Duo]] · [[Ring-Zero]] · [[Intrinsic-Distribution-Matching]] · 개념 [[메타데이터-부재-추론]] 인접 언급). [[Ming-Image-0.2-Design]](12-02 · 6B DiT 디자인 T2I · 트렌딩 15위)가 엔티티 신설 트리거 — **LLM/RL에서 T2I 디자인 생성으로 축 확장**이 관측됨.
- [[원본-파생-역전]] 단서: 원본 dl30 1,623 vs Comfy-Org 재포장 249,259(≈154배) — 이 조직의 유통은 ComfyUI 관문을 통과한다.
- ⚠️ 운영 주체 표기는 볼트 미확인 — 페이지에는 "inclusionAI" 조직명만 기록(추측 기재 회피).

## 관련 페이지
- [[Duo]] · [[Ring-Zero]] · [[Intrinsic-Distribution-Matching]] — 기존 수록(Ling 계열) · [[Ming-Image-0.2-Design]] — 신설 트리거
- [[Comfy-Org]] — 재포장 관문 · [[원본-파생-역전]] · [[video-saas]]

> [!update] 🔄 **2026-12-13 — [[Ling-3.2-flash]] 편입: Ling 계열이 "560B/활성 25B 멀티모달 하이브리드-리니어 MoE"로 상단 확장**
> 조직의 Ling 계열 기존 수록이 RL/에이전트 모델(Duo · Ring-Zero) 중심이었는데, 3.2-flash(12-07 생성 · MIT · dl 3,786)로 **총량 560B · 활성 25B · 512 전문가(활성 8) · 1M 컨텍스트 · 텍스트/이미지/영상 입력**까지 커버가 이어졌다. 카드 개선 축(DeepSWE · Terminal-Bench-Science · GDP.pdf)은 전부 에이전트·문서 처리 — 조직 차원에서도 에이전트 축 밀도가 높아지는 중. 🏆 AA-Briefcase Elo 비교 축에 볼트 기보유 **[[GLM-5.3-Flash]](1,448)** 가 등장(1,534 대비) — 타사 카드가 볼트 기보유 모델을 벤치마킹한 첫 좌표.
> ⚖️ 이번엔 12-02 Ming-Image와 달리 **원본 직배포**(Comfy 관문 경유 없음) · 권장 하드웨어 8×141GB로 개인 로컬 실행 밖.

## 원본
- 조직: inclusionAI — HF 조직명
- 확인: ✅ HF API 조직 모델 수 260 · Ming-Image dl/♥(12-02 실측) · 🔴 조직 운영 주체·GitHub 관계 미조회
- 신뢰도: ⭐⭐⭐ (대형 조직 · 260 모델 / 개별 모델 품질은 각 소스 페이지 참조)

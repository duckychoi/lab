---
title: ccore — Three.js 3D 장르 특화 파인튜닝 제공자
type: entity
domain: local-llm
tags: [entity, huggingface, fine-tune, threejs, 3d, synthetic-data]
created: 2026-12-02
updated: 2026-12-02
sources: [Qwen3.5-4B-3D-Coder.md, Inkling-2-Mini-3D-Coder.md]
reliability: low
---

# ccore

**HF 조직**: https://huggingface.co/ccore — **모델 5개**(볼트 API 12-02 실측)

> [!insight] 핵심 인사이트 — "좁은 장르 + 합성 데이터" 레시피를 base를 갈아끼우며 반복하는 개인 제공자
> Three.js 3D 장면 생성 장르 특화 파인튜닝 3연작: ① [[Qwen3.5-4B-3D-Coder]](Qwen3.5-4B · 풀 파인튜닝 59h10m · MiniMax M3.1 Flash 생성 합성 데이터 4,146예 · dl30 190k) ② [[Qwen3.5-4B-GLB-3D-Coder]](GLB 내보내기 특화) ③ [[Inkling-2-Mini-3D-Coder]](12-02 · base만 thinkingmachines/Inkling-2-Mini로 교체 · rank-16 LoRA · 64K 컷오프 도달 12/70 → 0/70 · dl30 41,088).
- 🎯 **③이 보여준 것**: 같은 데이터셋 계열(ThreeJS-3D-Scenes v1+v2)을 **다른 base에 재적용** — "합성 데이터 → 소형 특화" 레시피가 base에 대해 이식 가능하다는 개인 규모 증명.
- 🔴 **공통 한계**: 정량 벤치 0건 — 평가는 전부 자체 패널(Qwen3.5판은 개발용 프롬프트 8개, Inkling판은 70회 패널 + 육안 렌더 판정). ③은 **배포 체크포인트가 최적이 아님을 스스로 공개**(epoch 4 59/70 > 배포 epoch 5 56/70 — [[자기제한-명시]] 인접 양성).
- ⚠️ 학습 데이터가 타사 모델(MiniMax) 출력 — 약관상 경쟁 모델 학습 허용 여부 미확인(① 페이지 기록 유지).

## 관련 페이지
- [[Qwen3.5-4B-3D-Coder]] · [[Qwen3.5-4B-GLB-3D-Coder]] · [[Inkling-2-Mini-3D-Coder]] — 신설 트리거
- [[Thinking-Machines-Lab]] — ③의 base 제공 · [[특화-역류]] · [[local-llm]]

## 원본
- 조직: ccore — HF 조직명(개인 추정 — GitHub 등 실체 미확인)
- 확인: ✅ HF API 조직 모델 수 5 · ③ dl30 41,088(12-02 실측) · 🔴 제공자 실체·국적·수익 모델 미조회
- 신뢰도: ⭐⭐ (볼트 실측 3건 축적 / 정량 벤치 0건 · 실체 미확인)

---
title: "ccore/Inkling-2-Mini-3D-Coder — Three.js 3D 장면 HTML 생성, 토큰 34.7% 절감 · 64K 컷오프 12/70 → 0/70 (LoRA 파생)"
type: source
domain: local-llm
tags: [local-llm, lora, finetune, code-generation, threejs, hf-model]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/ccore/Inkling-2-Mini-3D-Coder]
reliability: medium
---

**다운로드**: 30일 **41,088**(볼트 12-02 실측 — 수집기 23,424 보고, +17.6k 증가) · 좋아요 131 · Apache-2.0(원본 상속 · 데이터셋 MIT) · base_model thinkingmachines/Inkling-2-Mini(finetune) · 생성 2026-11-29 · 수정 11-30

## 핵심 인사이트
> [!insight] rank-16 LoRA 하나로 "컨텍스트 한도 도달" 문제를 사실상 해소 — 덜 쓰는 게 곧 잘 쓰는 것
> Inkling-2-Mini에 Tinker로 rank-16 LoRA 학습(ccore/ThreeJS-3D-Scenes v1 3,889 + v2 3,248 = 7,137 대화, 데이터셋 커밋 고정 링크 공개). 64K 컨텍스트 컷오프 도달 12/70 → **0/70**, 평균 생성 토큰 −34.7%(컷오프 재실행 반영 시 −35.8%).

## 도메인별 추출 (local-llm)
- **실용성**: 장면 설명 → 단일 HTML(Three.js 0.160 코어만) 생성. 70회 패널 완결 HTML 57/70 → 70/70. 로컬에서 3D 웹 장면 시안을 64K 안에 끝내야 할 때 원본 대신 쓸 후보.
- **트레이드오프(자기신고 · 19장면 · 75쌍 · 64K 컨텍스트 · temp 1.0 · 추론 effort 0.9)**: 브라우저 정상 렌더 44/70 → 56/70. **지는 행: 배포한 epoch 5의 정상 렌더 56/70 < epoch 4 59/70**(토큰 절감은 34.2% vs 34.7%로 거의 같음) — 덜 렌더되는 체크포인트를 배포.
- **한계**: "정상 렌더 = 실행됨"일 뿐 프롬프트 충실도는 육안 판정(카드 명시). 빅토리아 온실은 실패 후 temp 0.8 재시도 결과를 게재. "early preview" · GGUF 교체 가능성 명시.
- **오픈소스 구현체**: Q4_K_M · Q8_0 · F16 GGUF + 병합 BF16 + LoRA 어댑터 단독 제공.
- **판정**: 가중치 튜닝 파생 — 볼트 11-30 판정 5에 따라 수록(판정 4 비해당). [[Qwen3.5-4B-3D-Coder]] 제작자 [[ccore]]의 후속.

> [!warning] epoch 4 vs 5
> 정상 렌더 성공률은 epoch 4가 더 높음(59 vs 56 / 70) — 사용 시 epoch 4 가중치 선택 고려(배포판은 epoch 5).

## 관련 페이지
- [[Qwen3.5-4B-3D-Coder]] · [[ccore]] · [[Inkling-2-Mini-GGUF]] · [[Thinking-Machines-Lab]] · [[local-llm]]

## 원본
- 출처: https://huggingface.co/ccore/Inkling-2-Mini-3D-Coder
- 확인 범위: HF API(dl · 좋아요) 12-02 실측 / 카드 표는 수집기 열람
- 신뢰도: ⭐⭐⭐ (dl 41k)

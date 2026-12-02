---
title: "colinb83/MAGI-2-preview-NVFP4 — 114B(활성 6B) AV 생성 MoE를 96GB GPU 1장에, 오차 8%를 공개한 제3자 양자화"
type: source
domain: video-saas
tags: [video-saas, quantization, nvfp4, comfyui, video-generation, hf-model]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/colinb83/MAGI-2-preview-NVFP4]
reliability: medium
---

**다운로드**: 30일 **96,204**(볼트 12-02 실측 — 수집기 65,987 보고, +30k 증가) · 좋아요 70 · Apache-2.0(원본 상속) · base_model [[sand-ai]]/MAGI-2-preview(quantized · 원본 생성 08-03 · API dl 0 표시 재확인 · 좋아요 510 · 트렌딩 13위) · 생성 2026-11-26 · 수정 11-28 · ComfyUI 노드 Colnb83/comfyui-magi2-native

## 핵심 인사이트
> [!insight] Hopper 8장 요구 모델을 96GB 1장으로 — NVFP4 전문가 가중치 + "역양자화 실행" 저장 포맷
> MoE 전문가 텐서 217.4 GB → 61.2 GB(전체 228.1 → 71.8). NVFP4(블록 16 · E4M3 스케일 · 4.5비트/가중치, 캘리브레이션 없음), 실행 시 bf16 역양자화 — **4비트 런타임이 아님**을 카드가 명시.

## 도메인별 추출 (video-saas)
- **워크플로우**: RTX PRO 6000(96 GB) 1장 ComfyUI — 540p 100스텝 32분 47초(피크 90.2 GiB) · 1080p(3+5스텝) 18분 31초. 2장 기준 FP8 대비 로드 60.5 → 9.5 s, GPU당 피크 83.3 → 60.6 GiB, 스텝 12.6 → 11.7 s.
- **지는 행(자기신고)**: 가중치 상대 오차 FP8 2.62% → **8.13–8.39%**, 실활성 MoE 출력 오차 2.3–3.6% → **6.2–10.9%**. 화질 · 음질 비교는 눈과 귀로만.
- **트레이드오프**: 부분 오프로드 불가 · 호스트 RAM 64 GB 필요. 텍스트 인코더(Qwen3.5, 52 GB) · 오디오 VAE는 원본 저장소 별도 필요.
- **경쟁 우위 빈틈**: MAGI-2를 단일 워크스테이션 GPU로 돌리는 사실상 유일 경로 — 96 GB 미만은 불가.
- **액션**: 96 GB GPU 보유 시에만 후보. 품질은 자체 확인 필요(정식 품질 지표 미측정).

> [!insight] 제3자 양자화 수록 판정 — 판정 4 비해당
> 볼트가 원본(sand-ai/MAGI-2-preview)을 보유하지 않았고, NVFP4 전환 + 자기 실측 · 오차 표가 실질 부가가치라 수록(12-02 판정). 단 **품질 지표 미측정**은 유지할 한계 — → [[원본-파생-역전]]

> [!insight] [[자기제한-명시]] 긍정 사례
> "화질 · 음질은 눈과 귀로만 비교, 정식 품질 지표 미측정" · "4비트 런타임이 아님" · "부분 오프로드 불가 · 호스트 RAM 64 GB 필요"를 카드가 명시.

> [!warning] 원본 dl=0 이상 재확인
> sand-ai/MAGI-2-preview API 다운로드 0 표시 — 12-01 · 12-02 양일 재확인. 좋아요 510 · 트렌딩 13위와 모순. 원인 미확인(HF 측 카운팅 이상 추정, 결론 보류).

## 관련 페이지
- [[sand-ai]] · [[colinb83]] · [[Ming-Image-0.2-Design]] · [[원본-파생-역전]] · [[자기제한-명시]] · [[video-saas]]

## 원본
- 출처: https://huggingface.co/colinb83/MAGI-2-preview-NVFP4
- 확인 범위: HF API(dl · 좋아요) 12-02 실측 · 원본 dl=0 재확인 / 카드 실측 표는 수집기 열람
- 신뢰도: ⭐⭐⭐ (dl 96k)

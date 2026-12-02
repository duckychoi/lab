---
title: colinb83 — 제3자 NVFP4 양자화 · ComfyUI 노드 제공자
type: entity
domain: video-saas
tags: [entity, huggingface, quantization, nvfp4, comfyui, video-generation]
created: 2026-12-02
updated: 2026-12-02
sources: [MAGI-2-preview-NVFP4.md]
reliability: low
---

# colinb83

**HF 조직**: https://huggingface.co/colinb83 — **모델 4개**(볼트 API 12-02 실측) · GitHub: https://github.com/Colnb83

> [!insight] 핵심 인사이트 — "원본이 못 돌리는 하드웨어로 돌려주는" 제3자 포장 제공자
> [[MAGI-2-preview-NVFP4]](12-02 · sand-ai/MAGI-2-preview 114B MoE를 NVFP4로 217.4→61.2 GB 압축 · RTX PRO 6000 96GB 1장 경로 · dl30 96,204)가 신설 트리거. 파생 모델 + 자체 ComfyUI 노드(Colnb83/comfyui-magi2-native)를 **세트로 배포** — 가중치만 두고 노드를 생략하는 제공자와 달리 실행 경로까지 닫는 유형.
- 🎯 [[자기제한-명시]] 양성: 오차(가중치 8.13–8.39% · MoE 출력 6.2–10.9%)를 자기신고하고 "품질 지표 미측정"을 명시.
- 🔴 미확인: 제공자 실체(개인/팀) · 4개 모델 전체 목록 · 다른 양자화 라인 · 품질 독립 검증 전부 미조회. 원본 라이선스(Apache-2.0) 상속 표기는 카드 기준.

## 관련 페이지
- [[MAGI-2-preview-NVFP4]] — 신설 트리거 · [[sand-ai]] — 원본 제공자
- [[원본-파생-역전]] — 제3자 양자화 수록 판정 3번째 · [[Comfy-Org]] — 같은 "실행 경로 닫기" 유형의 조직판
- [[video-saas]]

## 원본
- 조직: colinb83 — HF/GitHub 핸들
- 확인: ✅ HF API 조직 모델 수 4 · MAGI-2 dl30 96,204(12-02 실측) · 🔴 실체·전체 모델 라인 미조회
- 신뢰도: ⭐⭐ (볼트 실측 1건 / 오차 자기신고는 양성, 품질 독립 검증 0)

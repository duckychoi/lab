---
title: "Alissonerdx/TE-PK-Minimax-H3 — MiniMax-H3의 32B 텍스트 인코더를 소형 모델로 대체하는 'Plato's Key' 투영 어댑터 (ComfyUI)"
type: source
domain: video-saas
tags: [video-saas, adapter, text-encoder, minimax, comfyui, hf-model]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3]
reliability: medium
---

**다운로드**: 30일 **17,961**(볼트 12-02 실측 = 수집기 일치 · trendingScore 44.5 · 트렌딩 56위) · 좋아요 218 · 카드 표기 apache-2.0 ↔ GitHub LICENSE **GPL-3.0**(12-02 API spdx 재확인 — 불일치, 아래 경고) · base_model 미기재 · 생성 2026-11-26 · 수정 11-29 · 커스텀 노드 alisson-anjos/ComfyUI-H3-Text-Encoders(★59)

## 핵심 인사이트
> [!insight] 32B 인코더의 임베딩 공간을 9B/4B가 "사상"해 쓰는 경로 — 단 이 어댑터는 H3 본체 없이는 무용이고, H3는 대한민국을 제외 지역으로 지정
> MiniMax-H3(T2VA · FL2VA · Ref2VA)가 쓰는 Qwen3-VL-32B 50층 임베딩 공간(5,120차원)으로 소형 LLM/VLM 은닉 상태를 사상하는 어댑터 모음 — 무학습 릿지 회귀(`pk_ridge`) + rank-32 텍스트 인코더 LoRA(`pk_lora`, 권장) + 실험적 비전 경로(`pk_lora_vision`, W_vision + rank-16 비전 LoRA). Stanford Hazy Research "Plato's Key"에서 착안. DiT 변경 0, 단일 .safetensors.

## 도메인별 추출 (video-saas)
- **수치(카드/metrics 자기신고)**: `pk_lora` 최대 cos 98.0% · 인용문 96.4%, v3 릿지 Qwen 계열 val R² 0.984–0.992 · **Gemma 4 계열 val cos 0.65–0.72 · R² 0.57–0.82**(토크나이저가 달라 선형 사상이 약함 — 그래서 LoRA 필요하다고 카드가 설명).
- **지는 행 · 한계**: 수치는 전부 **임베딩 공간 근사도**이고 실제 영상 · 음성 품질 지표는 없음. 비전 변형은 "아직 철저히 테스트되지 않았다"고 카드 명시. metrics.json(구버전 키)은 cos ~0.89 · R² ~0.03으로 v3 릿지(R² ~0.99)와 크게 다름 — 정규화 차이 추정, **원인 미확인** → 인용 시 v3 수치만 사용.
- **기능 벤치마킹**: H3를 쓸 권리가 있는 환경이라면 32B 인코더(VRAM 큼) 대신 9B/4B로 돌릴 수 있는 경로. ComfyUI 커스텀 노드 제공(★59).
- **액션(국내 기준)**: **보류** — H3 사용 자체가 MiniMax 사전 승인 필요([[MiniMax-H3]] Excluded Territories, 볼트 11-12 확인).

> [!warning] 라이선스 불일치 (원문 직접 확인)
> 카드는 Apache 2.0이라며 GitHub LICENSE를 링크하지만 그 파일은 **GPL-3.0**(원문 1행 · GitHub API spdx GPL-3.0 확인 · HF 저장소에는 LICENSE 파일 없음 404) — 수집기 보고와 일치. 인용 시 GPL-3.0을 정본으로. [[배포출처-봉인]] · [[문서내-값충돌]] 이웃 사례.

> [!warning] [[라이선스-지역-제외]] 11번째 — 의존성 기반 승계 신유형
> 어댑터는 MiniMax-H3 본체 없이는 무용하고 H3 LICENSE는 대한민국을 Excluded Territories로 지정 — 라이선스 문서 승계([[pi-H3]]식)가 아니라 **기능적 의존으로 지역 제외가 실질 적용**되는 유형. 서울 사용자는 H3 사용 전 MiniMax 사전 승인 필요 → 국내 승인 전 보류.

## 관련 페이지
- [[Alissonerdx]] · [[MiniMax-H3]] · [[라이선스-지역-제외]] · [[배포출처-봉인]] · [[video-saas]]

## 원본
- 출처: https://huggingface.co/Alissonerdx/TE-PK-Minimax-H3
- 확인 범위: HF API(dl · 좋아요) 12-02 실측 · GitHub API(spdx) 재확인 / 카드 수치는 수집기 열람
- 신뢰도: ⭐⭐⭐ (dl 18k · 라이선스 불명확 — 실측값 자체는 안정)

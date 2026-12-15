---
title: "project-maya — 수백B급 MoE를 개인 GPU에서: 모델별 전용 추론 엔진 9종"
type: source
domain: local-llm
tags: [local-llm, github-trending, moe, offloading, inference-engine, quantization, home-lab]
created: 2026-12-15
updated: 2026-12-15
sources: [https://github.com/mw00/project-maya]
reliability: high
---

**모델/레포**: mw00/project-maya · ★**4,026**(당일 +64 — 볼트 GitHub API 정확 일치) · C++ · MIT(Qwen4 엔진은 별도 Project Maya Attribution License) · 생성 2026-10-06 · README 전문 열람(65,414B) · 모델별 전용 엔진 **9종**, OpenAI·Anthropic 호환 API, 동시 요청 최대 8

## 핵심 인사이트
> [!insight] "전용 엔진 다발"이라는 선택 — 범용 런타임이 포기한 수백B MoE의 홈랩 구동
> GLM-5.3(744B · 활성 40B) · DeepSeek-V4.1-Flash-1017(748B) · GLM-5.3-Flash(321B) · MiniMax-M3.1-Flash(428B) · Inkling 2 Small(594B) · Hy4-Flash(220B) · Ling-3.2-air(128B) 등 **모델마다 전용 엔진+양자화 변형**을 배포. 자주 쓰는 전문가는 GPU, 다음은 RAM, 나머지는 NVMe/SSD에 두고 **대화 중 이동**(MoE 오프로딩의 실용적 정점). [[MoE-오프로딩]] 신설 — ktransformers · airllm 계열의 후속. 수치(README 주장): GLM-5.3-Flash Maya 퀀트가 FP8 대비 제로샷 정확도 **97.7–99.2%** 유지, DeepSeek Maya-S 다음토큰 일치 **92.6%**, 사용자 측정 디코드 최대 **149 tok/s**(RTX 5090×2 + 4090) · 124(2×H100) · 118(4×4090).

> [!note] 메모리 좌표 (README 열람 — [[MoE-오프로딩]] 핵심 데이터)
> GLM-5.3 Maya-XS **170.0GB**(192GB RAM+VRAM 풀, V100부터) · GLM-5.3-Flash Maya-S **96.5GB**(24GB 카드 이하용 Maya-S24 별도) · DeepSeek-V4.1-Flash Maya-S **340GB**(SSD에서 읽기 — **Engram 테이블은 SSD 상주**) · XS v2 **277GB**(128GB PC 통째 — v2가 원본과 12% 더 가깝고 쓰기 20% 빠름) · Inkling 2 Small IQ2_XXS-mix **150GB** · Ling-3.2-air XS **36.9GB**(8GB 카드부터) · Qwen4-35B FITQ 4.0bpw **30.2GB(10.6GB n-gram 테이블 포함)**. n-gram 테이블 + MTP 드래프터로 디코드 보조 — [[자기투기-디퓨전]](ZAYA1.5)와 같은 배치의 "드래프트로 디코드 회수" 계열.

> [!warning] 요구량 확인 필수 + 자사 수치
> "RAM+VRAM 합계" 요구량이 수십~수백 GB — 8GB VRAM 카드만으로는 부족하고 시스템 RAM이 병목. 정확도 유지 수치는 전부 자사 측정(방법론 미상세). 디코드 속도는 **사용자 측정** 인용이라 재현 환경에 따라 달라진다.

## 도메인별 추출
- **실용성 판단**: 실배포 가능 — 조건은 RAM+VRAM 합계(문서 docs/MEMORY.md 좌표 제공). Hy4-Flash는 8GB 카드부터, GLM-5.3은 192GB 풀부터.
- **메모리 아키텍처**: 전문가 핫-콜드 마이그레이션 + n-gram/MTP 드래프트 + Engram 테이블 SSD 상주 — 층별·테이블별 다른 저장소 계층.
- **Hermes 적용**: OpenAI 호환 API → ChinameBot 백엔드로 직결 가능. 단 744B급은 홈랩 RAM 192GB+ 전제.
- **트레이드오프**: 8GB 카드 진입점 ↔ 품질(Maya-XS) ↔ 속도(Maya-S) 3축 — 변형 이름이 축을 코드화(Maya-S24 · XS · M · L · Derisked).
- **오픈소스 구현체**: 본 레포. 파생 GGUF는 peasantsmith 명의(Inkling-2-Small-GGUF 등).

## 관련 페이지
- [[MoE-오프로딩]] — 신설 개념(좌표 데이터)
- [[자기투기-디퓨전]] · [[ZAYA1.5-8B-Diffusion]] — 드래프트 디코딩 계열(같은 배치)
- [[ktransformers]] · [[airllm]] — 선행 오프로딩 소스
- [[Inkling-2-Small]] · [[Inkling-2-Mini-Base]] — Maya가 지원하는 모델
- [[Ling-3.2-flash]] — inclusionAI 계열 좌표

## 원본
- 출처: https://github.com/mw00/project-maya
- 신뢰도: ⭐⭐⭐ (★4,026 · README 65KB 전문 열람 — 정확도·속도 수치는 자사/사용자 측정)

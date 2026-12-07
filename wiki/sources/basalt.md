---
title: basalt — Blackwell GPU 전용 로컬 LLM 추론 엔진, MoE 전문가를 시스템 RAM에 두고 OpenAI·Anthropic API로 서빙
type: source
domain: local-llm
tags: [local-llm, inference-engine, blackwell, moe, speculative-decoding, strata-fork, on-device]
created: 2026-12-07
updated: 2026-12-07
sources: [https://github.com/jesdga95/basalt]
reliability: medium
---

# basalt — ★3,676

**URL**: https://github.com/jesdga95/basalt
**지표**: ★3,676(12-07 볼트 API 실측 · 수집기 12-07 3,669 — 대차 없음) · 오늘 +304 · MIT · 생성 2026-10-06 · 마지막 push 2026-12-07

## 핵심 인사이트
> [!insight] **포크가 하드웨어 특화로 분화 — Strata(범용 소비자 GPU)에서 basalt(Blackwell sm_120 전용)로**
> [[Strata]](12-06 수록) 포크. NVIDIA Blackwell(sm_120 — RTX 50 계열 · DGX Spark GB10 · RTX Spark 노트북)만 지원, CUDA 13 필요. 핵심 아이디어는 **VRAM에 안 들어가는 MoE 전문가를 시스템 RAM에 두고** 다중 GPU를 선택적으로 쓰는 것 — 35B급 MoE(활성 3B)라 전문가 접근이 국소적이라 RAM 오프로딩이 성립한다. 모델별로 MTP · DFlash 2 · DSpark 드래프터가 기본 켜짐, 최대 1M 컨텍스트, Qwen 3종은 영상 입력(FFmpeg 필요). 전용 `.basalt` 팩을 HF에서 받아 사용.
> 🏆 **[[원본-파생-역전]] 관측값 갱신** — 파생 팩 jesdga/Qwen4-35B-A3B-Basalt dl30 632,966(12-07 수집기) vs 원본 [[Qwen4-35B-A3B]] 102,783(12-07 볼트 실측) → **파생이 원본의 약 6.2배**. unsloth GGUF(11.2M, 109배) 다음급 재배포형. 레포 자체보다 팩 유통이 먼저 크지는 사례.

> [!warning] 하드웨어 게이트가 제품의 전제다
> RTX 50 계열 · DGX Spark 보유자만 해당 — 맥북 · RTX 40 이하 · AMD · Intel은 지원 밖. **README에 속도 수치 없음**(정밀도 문서만 링크) — "RAM 오프로딩으로 VRAM 부족 해소"의 실측 tok/s가 없다. 프리빌드는 glibc 2.38 필요 — Ubuntu 22.04에선 소스 빌드.

## 도메인별 추출 (local-llm)
- **실용성 판단**: 하드웨어 요건이 볼트 환경과 불일치 — 맥북 사용자는 해당 없음. Blackwell 보유 시에만 후보. 활성 3B MoE + RAM 전문가 오프로딩 조합은 "VRAM 8GB에서 35B급"이라는 흥미로운 지점이지만 검증 수치 부재.
- **메모리 아키텍처**: MoE 전문가 가중치의 CPU-RAM 상주 + GPU 선택적 사용. KV 캐시는 GPU 유지. 드래프터(MTP · DFlash 2 · DSpark) 기본 켜짐 — [[Qwen4-35B-A3B]]의 MTP 자체 드래프트와 같은 계열을 포크에서도 채택.
- **Hermes(ChinameBot) 적용**: NO — Blackwell 전용이어도 하드웨어 미보유. 구조 관점(Strata API 호환 서빙 + 팩 유통)은 [[Strata]] 페이지와 공유.
- **트레이드오프**: 전문가 RAM 오프로딩은 VRAM 대신 시스템 RAM 대역폭을 소비 — PCle 병목이 tok/s로 직결되나 README에 수치가 없어 판단 불가. 지원 모델 10종(Qwen3.8-Flash-Next · DeepSeek-V4.1-Flash · Qwen3.8-27B · Qwen4-35B-A3B · Gemma 4 · GLM-5.3-Flash 등)으로 [[Strata]]보다 좁은 가능성.
- **오픈소스 구현체**: MIT · push 12-07(활성 유지) · HF 팩 유통(jesdga 조직) — 설치 파일 계열 존재.

## 관련 페이지
- [[Strata]] — 포크 원본(12-06 수록)
- [[Qwen4-35B-A3B]] — 대표 서빙 대상 모델(파생 팩 역전 추적)
- [[Qwen]] — 원본 조직
- [[원본-파생-역전]] — 팩 6.2배 관측
- [[local-llm]]

## 원본
- 출처: https://github.com/jesdga95/basalt
- 검증: 볼트 GitHub API 실측 2026-12-07 — ★3,676(수집기 3,669 대비 +7, 대차 없음) · MIT · push 2026-12-07
- 신뢰도: ⭐⭐ (★3.7k · 활성 포크 · 속도 수치 0건 · 하드웨어 전용으로 실측 가능한 표본 희소)

---
title: Strata — 소비자 GPU · Mac에서 대형 MoE를 돌리는 원클릭 로컬 추론 엔진 + 데스크톱 앱 (C++, 자체 "Strata 팩" 양자화)
type: source
domain: local-llm
tags: [local-llm, edge-ai, slm, inference-engine, quantization, moe, on-device]
created: 2026-12-07
updated: 2026-12-07
sources: [https://github.com/Niko1221/Strata]
reliability: medium
---

# Strata — ★55,097

**URL**: https://github.com/Niko1221/Strata
**지표**: ★55,097(12-07 볼트 API 실측 · 수집기 12-06 52,421 — 하루 +2,676 가속 중) · 포크 6,067 · MIT · 생성 2026-09-24 · 최신 릴리스 v0.2.28(12-05) · v0.2.27(12-04) — **릴리스 박자가 하루 1개 수준**

## 핵심 인사이트
> [!insight] **"팩(pack)" 단위 배포가 로컬 LLM의 설치 장벽을 엔진 경쟁으로 바꿨다**
> 설치 파일 하나로 엔진 + 모델(Strata 팩)을 받아 Claude Code · Codex · OpenCode 등 코딩 도구에 OpenAI/Anthropic 호환 API로 연결한다. Qwen4-35B-A3B를 Compact 11.49GB(12GiB GPU) · Balanced 22.64GB · Ultra 28.08GB 3단으로 쪼개 공급하는 방식은 [[Qwen4-35B-A3B]] 볼트 기본 교체 후보의 **실행 경로**가 된다. 🎯 llama.cpp가 못 여는 팩까지 돌린다는 점에서 "로컬 LLM 실행기의 승격판" — 하드웨어 커버리지(RTX 20–50 · AMD RDNA3/4 · Intel Arc · Apple M1+ · DGX Spark)가 소비자 전면이라는 게 llama.cpp 생태계와의 실질 차별이다.
> 
> 볼트와의 연결: 볼트 소스 4쪽(DeepSeek-V4.1-Flash GSQ-RCO · Edge0 · splash 등)에서 이미 "Strata 단독 지원" · 비교 상대로 언급돼 왔으나 **엔진 자체 페이지는 이번이 처음**. 어제(12-05) [[원본-파생-역전]] 판정 4로 제외했던 strata-engine/Qwen4-35B-A3B-Strata 양자화 팩(dl 273,879로 하루 11배 증가)의 상위 엔진이 바로 이것 — 팩 제작진의 독립 레포가 정식 등재됐다.

> [!warning] README에 속도 수치가 없다 — "빠르다"는 검증 대상 아님
> 벤치마크는 커뮤니티 제출 문서(docs/COMMUNITY_BENCHMARKS.md) 링크뿐이고 공식 수치 0건. 양자화 팩 품질 공개(36프롬프트 5,760토큰 기준 원본 대비 다음 토큰 일치율 Ultra 97.6% · Balanced 96.8% · Compact 89.3%)는 모범 사례지만 **속도 주장 자체는 미검증** — 실행 스모크 전까지 "llama.cpp 대비 얼마나"는 알 수 없다([[자기제한-명시]] 반대로도 긍정으로도 아직 안 세는 상태 — 주장 자체가 없어 판정 대상이 아니며, "주장 없음 + 근거 없음"은 근거 등급 문제가 아니라 성숙도 문제다).

## 도메인별 추출 (local-llm)
- **실용성 판단**: Windows · Linux · Mac 원클릭 설치 + 코딩 도구 API 연결 — "로컬 LLM을 에이전트 하네스에 붙이는" 볼트 워크플로우( Claude Code + 로컬 모델)의 가장 짧은 경로 후보. 지연·속도 수치는 직접 실측 필요.
- **지원 모델**: Qwen4-35B-A3B(팩 3단) · Qwen3.8-Flash-Next · Tencent Hy4-Flash(RAM 64–128GiB + GPU 8–16GiB 오프로딩) · Inkling 2 Mini 등 — [[Qwen4-35B-A3B]] 스모크(actionable)의 실행 후보 1순위.
- **트레이드오프**: 팩 단위 배포는 설치를 쉽게 하지만 **팩 포맷 종속**을 만든다 — llama.cpp GGUF 생태계와 별도 축. 커뮤니티 벤치 의존은 신뢰도를 볼트 실측에 묶인다.
- **오픈소스 구현체**: MIT · C++ · v0.2.28(12-05) — 당장 설치 가능. 포크 [[basalt]](12-07 수집, Blackwell 전용)로 하드웨어 특화 갈래도 생김.
- **Hermes(ChinameBot) 적용**: 로컬 추론 백엔드 후보 — 단 속도 실측 전까지 llama.cpp 대비 우위 미확인. Qwen4 GGUF 스모크와 함께 병행 판단.

## 관련 페이지
- [[Qwen4-35B-A3B]] — Strata 팩 3단(Compact/Balanced/Ultra)으로 공급되는 볼트 기본 교체 후보
- [[원본-파생-역전]] — strata-engine 팩(273,879 dl)의 상위 엔진 등재 · 파생 생태계의 중심축
- [[basalt]] — Strata 포크(Blackwell 전용) — 엔진이 하드웨어별로 갈라지는 사례
- [[Qwen]] · [[에이전트-메모리-레이어]](코딩 하네스 연결 축)

## 원본
- 출처: https://github.com/Niko1221/Strata
- 검증: 볼트 GitHub API 실측 2026-12-07 — ★55,097 · MIT · push 12-05(수집기 12-06 ★52,421 대비 +2,676 자연 증가, 대차 없음)
- 신뢰도: ⭐⭐⭐ (★55k · 일일 릴리스 박자 · 팩 품질 일치율 공개 — 단 속도 공식 수치 0)
- 한계: 속도 주장 부재 — llama.cpp 대비 성능은 볼트 실행 스모크 전까지 미검증.

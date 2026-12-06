---
title: "MiniCPM5-15B-A2.5B — 온디바이스 에이전트용 15B MoE(활성 2.5B): 수학·코딩 강세, 롱컨텍스트 약세"
type: source
domain: local-llm
tags: [local-llm, slm, moe, on-device, gguf, math-coding, self-limiting, openbmb]
created: 2026-12-06
updated: 2026-12-06
sources: [https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B]
reliability: high
---

# MiniCPM5-15B-A2.5B — 온디바이스 에이전트용 15B MoE

**URL**: https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B
**지표**: dl30 **6,248**(12-06 볼트 HF API 실측 · 수집기 12-05 3,773 — 자연 증가) · ♥834(수집기 678) · safetensors 총 **15,002,556,640**(≈15B 정합 ✓) · Apache-2.0 · 생성 2026-11-18 · 수정 2026-12-03 · 트렌딩 15위 · **순위 기준 공식 openbmb/MiniCPM5-15B-A2.5B-GGUF dl 74,137 → 배수 14.76배**(수집 시점 · 수집기 "14.8배" ✓ — 볼트 실측 시점 수렴 중 11.86배)

## 핵심 인사이트
> [!insight] 🏆 **[[원본-파생-역전]] — Kolibri 선례 재확인: "순위는 공식 GGUF · URL은 원본"**
> 원본 dl30 3,773 vs **공식** GGUF 55,717 — 14.8배. 재포장형(비공식)이 아닌 **공식 GGUF**라 "재배포형"에 속하지 않는다 — Kolibri 선례("공식 GGUF · URL 원본") 그대로. OpenBMB는 GGUF를 자사가 배포하는 정식 경로 팀([[OpenBMB]] GGUF 카드 함정 — [[단위-불일치]] ① — 도 함께 기억할 것). 현재 배수는 11.86으로 수렴 중.

> [!insight] **표가 스스로 강·약을 그린다 — 수학·코딩 1위급 vs 롱컨텍스트 열세**
> 카드 표(자체 평가 위주, 11모델): 평균 64.4로 Qwen3.6-35B-A3B(59.9)보다 높음 — **AIME 2026 95.8 · HMMT Feb 2026 90.0 · IMO-ProofBench 64.1(Qwen3.6 28.0)** · LiveCodeBench v6 82.1 · SWE-Bench Verified 68.4 · Terminal-Bench v2.1 50.2 · AutomationBench 26.2. **Qwen3.6-35B-A3B에 지는 행**: MMLU-Pro 83.5 < 84.7 · **LongBench v2 128K 51.1 < 59.4** · GraphWalks 128K 92.3 < 96.0 · IFBench 64.3 < 66.7 · MultiChallenge 53.5 < 56.1 · NL2Repo 27.3 < 29.2 · QwenClaw 52.0 < 53.4. CMO 2026 공식 금메달(123/126) 주장, IMO 2026 32점은 **자체 채점**(재현 하네스 공개) — 채점 주체 구분까지 명시. [[자기제한-명시]] 긍정.

> [!note] 하드웨어 실측이 카드에 있다
> iPhone 18 Pro Max 디코딩 **52 tok/s**(메모리 제약 없는 조건) · 전문가 프리페치 라우팅 학습. Base · Midtrain · SFT 체크포인트와 GGUF · MLX · GPTQ · DSpark 드래프트까지 공개. 오늘 공개된 [[Qwen4-35B-A3B]]와 직접 비교는 카드에 없음.

## 도메인별 추출 (local-llm)
- **아키텍처**: 15B 총 / 2.5B 활성 MoE. 휴대폰 · PC 로컬 에이전트 타깃.
- **실용성 판단**: 저메모리 로컬 에이전트(수학·코딩) 후보 — 52 tok/s(iPhone) · 활성 2.5B. 긴 문서 처리(LongBench v2 128K)는 같은 급 Qwen보다 약하다는 점을 표가 스스로 보여줌.
- **Hermes 적용**: 조건부 — 수학·코딩 위주 워크로드에 한해 Qwen4-35B-A3B 대안. 롱컨텍스트 요구가 있으면 부적합. Qwen4 스모크와 병행 비교 권장.
- **트레이드오프**: IMO-ProofBench 64.1 vs Qwen3.6 28.0(수학 압승) ↔ LongBench v2 51.1 vs 59.4(롱컨텍스트 열세). IMO는 자체 채점.
- **오픈소스 구현체**: Apache-2.0 · GGUF/MLX/GPTQ 공식 배포 — 당장 설치 가능.

## 관련 페이지
- [[OpenBMB]] · [[MiniCPM5-2B]] · [[MiniCPM5-1B]] — 소속 · 시리즈
- [[원본-파생-역전]] — 공식 GGUF 14.8배(Kolibri 선례)
- [[단위-불일치]] — OpenBMB GGUF 카드 함정(md5 비교 규칙)
- [[자기제한-명시]] — 지는 행 + 채점 주체 구분
- [[Qwen4-35B-A3B]] · [[Ergo]] — 같은 배치 MoE
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B
- 검증: HF API 실측 2026-12-06 — dl 6,248 · ♥834 · safetensors 총 15,002,556,640(합계 정합) · 공식 GGUF dl 74,137. 카드 표 수치는 수집기 HTML 판독 인용
- 신뢰도: ⭐⭐⭐⭐ (safetensors 합계 실측 정합 · 자체 벤치 위주라 외부 검증은 제한적)

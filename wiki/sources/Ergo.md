---
title: "Ergo — 아마존 첫 오픈 가중치 코딩·에이전트 모델: 1.1T MoE(활성 55B) · 1M 컨텍스트 · MXFP4 626GB"
type: source
domain: ai-news
tags: [ai-news, moe, coding-agent, open-weights, license, self-limiting, amazon]
created: 2026-12-06
updated: 2026-12-06
sources: [https://huggingface.co/Amazon-FMR/Ergo]
reliability: high
---

# Ergo — Amazon 첫 오픈 가중치 코딩·에이전트 모델

**URL**: https://huggingface.co/Amazon-FMR/Ergo
**지표**: dl30 **20,274**(12-06 볼트 HF API 실측 · 수집기 12-05 17,772 MXFP4 레포 — 자연 증가) · ♥2,413(수집기 2,279) · safetensors 총 **1,105,550,933,760**(≈1.1T 정합 ✓) · BF16 레포 3,065 별도 · 트렌딩 2위(trendingScore 1,876 — 12-03 1위 · 12-04 2위에 이어 3일 연속 상위) · 자체 라이선스(Amazon Ergo Open-Weights License) · 생성 2026-11-23 · 공개 2026-12-01

## 핵심 인사이트
> [!insight] **"1위"는 자체 벤치에서만 — 공개 벤치 다수 패배를 표에 그대로 둔 오픈 가중치 데뷔**
> 256 전문가 중 8+1 활성, 텍스트 전용(이미지 불가), 항상 추론 모드(추론 강도 고정). **카드 표(오픈 가중치 비교)**: 자체 벤치 FMR-Bench AI SWE **65.4**(Kimi K3.1 Pro 58.6) · Ultra Long Horizon 20.5 · FrontierSWE v2 31.5로 1위 — 그러나 **공개 벤치는 다수에서 Kimi K3.1 Pro에 짐**: DeepSWE 74.2 < 77.9 · Terminal-Bench 4.0 46.2 < 63.3 · ProgramBench 23.5 < 24.1 · TB Science 21.3 < 35.7 · FrontierML 24.5 < 29.6 · AutomationBench-AA 70.0 < 73.3 · GDPval-AA 86.2 < 89.0(Inkling 2 Small 88.4 · GLM 5.3 87.4보다도 낮음) · Briefcase Elo 1615 < 1672. 한계 절에 "첫 시도 정확도는 최강 폐쇄 모델에 뒤짐 · 일반지식/과학추론 상대 점수 낮음" 명시 — [[자기제한-명시]] 긍정. [[Kimi-K3.1-Pro]]가 표상 오픈 가중치 최강 코딩 모델 유지.

> [!insight] **오픈 가중치 라이선스의 새 구간 — "MaaS 사업자 연매출 $2천만 초과 시 별도 계약"**
> 상업 이용 · 재배포 허용, **MaaS 사업자 연매출 2천만 달러 초과 시 별도 계약** — 지역 제외 조항은 없음(원문 확인). 개인·중소 규모는 자유, 대규모 MaaS만 유상화하는 구간제. Bedrock $1/$3 per 1M 토큰 · 400+ tok/s. 자체 호스팅은 SGLang · vLLM 첫날 지원(MXFP4 626GB · MXFP8 1.17TB · BF16 2.22TB).

## 도메인별 추출 (ai-news)
- **신뢰도**: dl30 20,274(볼트 실측 · MXFP4) · ♥2,413 · safetensors 1.1T 합계 정합 — 모델 규모 주장 실측 확인. 트렌딩 3일 연속 상위.
- **즉시 활용**: NO(자체 호스팅 — 626GB 불가) / 조건부 YES(Bedrock API — 저가 코딩 모델 후보, 단 공개 벤치상 Kimi K3.1 Pro가 더 강함).
- **6개월 영향력**: 하이퍼스케일러의 "오픈 가중치 + 구간제 라이선스" 데뷔 — MaaS 가격·라이선스 균형의 새 기준점. 자체 벤치 1위 주장과 공개 벤치 패배의 병기 형식이 표준이 될지 주목.
- **대체 관계**: Bedrock 코딩 워크로드의 Claude 대안 후보. 오픈 가중치 자체 호스팅 시 Kimi K3.1 Pro가 우위.
- **허와 실**: 허 — "1위"는 FMR-Bench(자체 벤치) 한정. 실 — 공개 벤치 패배를 표에 명시하고 한계 절까지 자인. 626GB로 개인 하드웨어 불가는 명백.
- **액션**: Bedrock 가격·지연 실측이 필요하면 API 스모크(비용 발생 — 우선순위 낮음).

## 관련 페이지
- [[Amazon]] — 소속(HC-DLM 이후 2번째 소스)
- [[Kimi-K3.1-Pro]] — 표상 오픈 가중치 최강 코딩 모델
- [[Qwen4-35B-A3B]] · [[MiniCPM5-15B-A2.5B]] — 같은 배치 MoE
- [[자기제한-명시]] — 한계 절 + 패배 표 공개
- [[ai-news]]

## 원본
- 출처: https://huggingface.co/Amazon-FMR/Ergo
- 검증: HF API 실측 2026-12-06 — dl 20,274 · ♥2,413 · safetensors 총 1,105,550,933,760(≈1.1T 정합). 카드 표·라이선스 문구는 수집기 HTML 판독 인용(라이선스 "원문 확인"은 수집기 기록)
- 신뢰도: ⭐⭐⭐⭐ (safetensors 합계 실측 정합 · 표 수치는 수집기 인용)

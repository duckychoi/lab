---
title: ERNIE-5.5-Flash-Preview — 280B MoE(활성 14B) · 1M 컨텍스트 에이전트 모델의 사후학습 중간 체크포인트
type: source
domain: local-llm
tags: [local-llm, moe, agent-model, baidu, ernie, mxfp4, kv-compression, self-limiting, parameter-notation]
created: 2026-12-05
updated: 2026-12-05
sources: [https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview]
reliability: medium
---

# baidu/ERNIE-5.5-Flash-Preview

**URL**: https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview (base: baidu/ERNIE-5.5-Flash-Base)
**지표(2026-12-05 볼트 API 실측)**: dl30 **12,485**(수집기 12-04 10,418 → +2,067) · ♥ **430**(+5) · trendingScore 34 · **Apache-2.0** · 생성 2026-11-23 · safetensors **299,559,241,286 파라미터(수집기 값 정확 일치)**

## 핵심 인사이트
> [!insight] 🏆 **[[자기제한-명시]] 긍정 — "학습 미완료 중간 체크포인트"를 먼저 선언하고 지는 행을 카드에 나란히 놓았다**
> 카드 스스로 *"학습 미완료 중간 체크포인트, 일부 능력 부족 가능"* 명시 + 표(20 벤치, 자체 평가)에 **이긴 행과 지는 행을 나란히**: AutomationBench **61.9 > Claude Opus 5.5 58.0** · MCP-Atlas 84.6 · SpreadsheetBench V2 36.4 ↔ **DeepSWE 71.2 < DeepSeek-V4.1-Flash 77.0** · APEX-Agents 64.2 < Hy4 77.6 · BrowseComp 87.4 < Hy4 91.8 · Agents' Last Exam 29.0 < DeepSeek 35.2 · Terminal-Bench-Science 21.0 vs Opus 63.3. 📌 11-28 이후 관찰된 **"카드 채널 열위 공개" 문화의 대형 모델 확장** — 280B급이 프런티어와의 격차를 스스로 숫자로 남긴다. ⚠️ 단 전원 **자체 평가**라 제3자 재현 없음.

> [!insight] 🔴 **[[파라미터-다중표기]] — 카드 표기 280B ↔ safetensors 합계 299.56B, 차이 19.56B**
> 차이는 **DSpark 병렬 드래프트 헤드 포함 추정(미확인)** — 카드 표기와 텐서 합계가 7% 어긋난 상태로 유통 중. 🎯 **아키텍처 자체는 상세 공개**: 43층(1 dense + 42 MoE · 전문가 512개 중 top-10) · **37층 HCA(128토큰당 KV 1개) + 6층 희소 어텐션**으로 KV 축소 · 라우팅 전문가 **MXFP4(W4A8 양자화 인지 학습)** · DSpark 병렬 드래프트 헤드 내장. 용도 강조: 코딩·게임엔진·Blender/CAD 스크립트·문서·**영상 제작(1–2시간 단일 작업)** 에이전트 학습.

## 도메인별 추출 (local-llm)
- **실용성 판단**: **로컬 개인 GPU 불가**(약 300B) — 셀프호스팅 서버급 에이전트 백엔드 후보. 서빙 예시 SGLang TP4(FP4 커널 없는 하드웨어는 FP8/BF16 레포 사용). **정식판 대기 권장**(카드 자인) → 지금은 관찰 대상.
- **KV 아키텍처 관심점**: HCA 128:1 KV 압축 + 희소 어텐션 혼합은 1M 컨텍스트를 에이전트 용도로 서빙하는 실용 설계 — [[agent-memory]] 계열 KV 압축 관측과 같은 방향(볼트 개념 페이지 🟡 [[에이전트-메모리-레이어]]).
- **대체 관계**: 같은 배치의 [[Unlimited-SVG]]와 함께 **Baidu가 HF에 동시 2건 출하** — ERNIE 라인(범용 에이전트 백본) + 특화 모델(SVG)의 조합 출하 패턴. 비교 대상 볼트 보유: [[DeepSeek-V4.1-Flash]] · [[Hy4-flash-GGUF]](Hy4 계열).
- **Hermes/ChinameBot 적용**: NO — 규모 초과. 정식판 나오면 서버급 벤치 재검토.

## 관련 페이지
- [[Baidu]] — 소속(ERNIE 계열 · [[Beers]] 동일 조직)
- [[자기제한-명시]] — 중간 체크포인트 선언 + 열위 공개
- [[파라미터-다중표기]] — 280B vs 299.56B
- [[DeepSeek-V4.1-Flash]] · [[Hy4-flash-GGUF]] — 카드 비교 대상(볼트 보유)
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview
- 검증: HF API 실호출(2026-12-05 — dl·likes·Apache-2.0·파라미터 수·생성일 일치 · safetensors 299,559,241,286 **정확 일치**) · 카드 표·아키텍처 서술은 수집기 12-04 판독 인용
- 신뢰도: ⭐⭐ (Apache-2.0 · 표 공개 + 중간 체크포인트 자인 · 전원 자체 평가 · 볼트 실행 0)

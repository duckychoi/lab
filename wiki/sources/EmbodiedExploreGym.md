---
title: "EmbodiedExploreGym — 307개 체화 탐색 과제로 MLLM 12종 평가, 갈림 축은 기억·상태추적 (arXiv 2611.36464)"
type: source
domain: slam-3dgs
tags: [slam-3dgs, robotics, embodied-ai, benchmark, mllm, evaluation]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/papers/2611.36464]
reliability: medium
---

**HF 업보트**: 84(볼트 12-02 실측 — 수집기 57 보고, +27 정상 증가) · 코드 NJU-LINK/EmbodiedExploreGym ★15(수집기) · 소속 [[NJU-LINK]] Lab · 게재 2026-11-26

## 핵심 인사이트
> [!insight] 체화 과제에서 모델 간 격차는 "보고 말하기"가 아니라 "기억·상태 추적" 축에서 가장 크게 벌어진다
> UnrealZoo 기반 3D 환경에서 1인칭 관측 + 통합 도구 인터페이스(공간 계산·경로 실행은 도구가 처리)로 과제 계획 능력만 평가. EmbodiedExploreBench = 실내외 11장면 · 12 과제 유형 · 307개 검증 과제.

## 도메인별 추출 (slam-3dgs)
- **평가 수치(표 2, 성공률 SR%)**: 종합 Gemini-4-Argon 67.43 · GPT-6.1-Sol 63.52 · Claude-Opus-5.5 62.21 · GPT-6-Astra 60.26 · Claude-Sonnet-5.5 58.31 … GPT-6-Luna 14.01(최하).
- **갈림 축 — MST(기억·상태추적)**: Gemini 63.46 vs Claude-Opus-5.5 40.38 · GPT-6-Sol 28.85 · DeepSeek-V4.1-Flash 11.54 — 종합 점수가 비슷한 모델도 이 축에서 1.5~5배 격차. [[복합지표-분해]] 직접 사례.
- **지는 행**: 1위 Gemini도 공간 행동·경로(SARE) 56.52 < GPT-6.1-Sol 58.70, 시각 탐색(VSS)은 Claude-Opus-5.5와 59.38 동률, 지시 추론(IRA)은 상위 4개 모델 79.63 동률.
- **실시간 가능성**: 해당 없음(벤치). 저수준 이동은 도구가 대신하므로 **실제 로봇 제어 능력 평가가 아님** — 계획 능력만.
- **응용 가능성**: 장기 에이전트 모델 선택 기준 — "기억·상태 추적" 축 점수로 고름. 상태 추정을 외부 도구에 위임할지 말지를 정하는 SLAM 파이프라인 설계와도 접점.

> [!insight] 복합지표 분해 사례 — "종합 1위"가 전 축 1위가 아니다
> 종합 1위 Gemini의 지는 행이 본문 표에 명시적. "최고는 무엇인가"에 답하려면 축별로 쪼개야 함 → [[복합지표-분해]]

## 관련 페이지
- [[NJU-LINK]] · [[복합지표-분해]] · [[MarrBench]] (같은 주의 고전 비전 평가 — 방향이 다른 보완재) · [[EmbodiedSkills]] · [[slam-3dgs]]

## 원본
- 출처: https://huggingface.co/papers/2611.36464 · 코드 https://github.com/NJU-LINK/EmbodiedExploreGym
- 확인 범위: HF papers API(업보트) 12-02 실측 / 표 2는 수집기 arXiv HTML 열람
- 신뢰도: ⭐⭐⭐ (up 84 · ★15)

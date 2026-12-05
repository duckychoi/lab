---
title: PuzzleMixEscape — 94레벨 3D 방탈출로 MLLM의 "탐색·추론·행동"을 분리 재는 벤치
type: source
domain: ai-news
tags: [ai-news, benchmark, embodied-agent, mllm, memory, planning, sample-size]
created: 2026-12-05
updated: 2026-12-05
sources: [https://huggingface.co/papers/2612.00725]
reliability: low
---

# PuzzleMixEscape — arXiv 2612.00725

**URL**: https://huggingface.co/papers/2612.00725 (볼트 arXiv XML 확인 — *"PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act"* · 12-01)
**지표**: 업보트 36(12-04 페이지 5위) · 소속 미표기(저자 3인) · 코드 https://github.com/r1234chen/PuzzleMixEscape(★2) · 게재 2026-12-01 · 94레벨 3D 방탈출

## 핵심 인사이트
> [!insight] **"아는데 못 한다"를 능력 축으로 분해한 벤치 — 수학 100% vs 계획 26–57%**
> 탐색 범위 × 퍼즐 복잡도로 4단계 난이도, 6개 능력(탐색·공간·물리·계획·수학·논리)을 분리. 표 3: 상위 모델은 **수학 퍼즐 PSR 100%**인데 **계획 퍼즐 26–57%로 최저** — 지식은 있고 다단계 행동이 무너진다. 표 2: GPT-6-astra Easy 97.4% → Medium-A 81.8% → **Hard 9.1%** · Claude-Opus-5.5 79.5→36.4→9.1 · Gemini-3.8-Flash · Qwen-3.8-Max · GPT-6.1-terra는 **Hard 0%**. 사람은 전 레벨 탈출(100%). ⚖️ **[[복합지표-분해]] 관점**: 실패를 "탐색 실패/추론 실패/행동 실패"로 강제 분해하는 벤치 설계 — [[GameBench]]와 같은 "분해를 강제하는 벤치" 계열.

> [!warning] 🔴 **Hard 9.1%는 표본 해상도 문제다 + 메모리 기법의 음효까지 공개**
> Hard 9.1%는 **레벨 수가 적어 1개 성공에 해당하는 값**(레벨 수 본문 확인 필요 — 볼트 미판독). Hard 0%와 9.1%의 차이는 "실력 차"가 아니라 **성공 0개 vs 1개**일 수 있다 → 난이도 간 비교 시 해상도 주의. 제안 메모리 **CoordMem**(기억 선별을 행동 선택과 분리)은 3모델 평균 탈출률 **+4.2%**지만 모델별 부록 표: GPT-6.1-terra는 선택형 49.9→49.9(변화 0), **전체 메모리 주입 시 terra · Qwen은 오히려 하락**(49.9→48.1 · 35.9→32.0) — 🏆 **[[에이전트-메모리-레이어]] 대조 사례: 메모리 기법의 효과는 작고 모델 의존적이며 음효도 있다.** 저자가 자기 제안의 한계를 부록에 숫자로 남긴 것은 긍정적.

## 도메인별 추출 (ai-news)
- **신뢰도**: ⭐ — ★2 · 소속 미표기 · Hard 레벨 수 미판독 · 볼트 본문 직접 판독 미실시. 단 6능력 분리 설계 + 자기 제안 한계 공개는 구조적으로 우수.
- **즉시 활용**: NO — 장기 계획·실패 행동 시각 인지의 약점 측정용. 볼트 워크플로와 직접 접점 없음.
- **6개월 영향력**: 임바디드 에이전트 벤치가 "탈출률" 하나로 요약되는 시대는 끝났다 — 능력별 분해 표가 표준이 되는 중.

## 관련 페이지
- [[GameBench]] — 같은 "분해 강제" 벤치 계열(볼트 보유)
- [[에이전트-메모리-레이어]] — CoordMem 음효 사례
- [[복합지표-분해]] — 능력 축 분해
- [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2612.00725
- 검증: arXiv XML 제목·게재일 실측(2026-12-05 일치) · 본문 표 2·3·부록 a 수치는 수집기 HTML 판독 인용
- 신뢰도: ⭐ (★2 · 소속 미표기 · Hard 표본 소 · 볼트 본문 직접 판독 미실시)

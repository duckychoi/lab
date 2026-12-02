---
title: "EvalOpt — 사람 선호 쌍에서 평가기 프로그램을 진화, 19개 도메인 전부 최고 69.6% (arXiv 2612.02431)"
type: source
domain: ai-news
tags: [ai-news, arxiv, evaluation, llm-as-judge, preference-learning]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/papers/2612.02431]
reliability: medium
---

**HF 업보트**: 46(볼트 12-02 실측 — 수집기 44 보고) · 코드 microsoft/EvalOpt ★11(볼트 12-02 실측 — 수집기 ★10) · 소속 [[Microsoft]] Research · 게재 2026-12-01

## 핵심 인사이트
> [!insight] 기반 모델은 고정하고 "평가 프로그램 전체"를 진화시킨다 — LLM-as-judge 프롬프트를 손으로 고치던 작업의 자동화
> 슬라이드 · 웹페이지 · 이미지 · 3D · 요약 · 번역 · 연구 아이디어 등 열린 출력의 **평가 프로그램**(기준 · 도구 검사 · 라우팅)을 사람 선호 피드백으로 진화. 불일치 기반 선호 마이닝(GPT-5.5 · GPT-5.6 Sol · GPT-6 Astra · Sonnet 4.6 판정 불일치 지점만 골라 사람에게 질의) + 유망 방향을 끝까지 파고드는 깊이 우선 진화. 평가기 실행 GPT-5.6 Sol(저추론), 검색 예산 = Seed 평가 1만 회 비용.

## 도메인별 추출 (ai-news)
- **수치(표 1 · A6)**: 전체 **69.6%**(Seed 61.5 · GEPA 64.1 · SkillOpt 63.9 · Meta-Harness 63.7), **19개 도메인 전부에서 최고**. 하류 효과: 블라인드 판정에서 EvalOpt 유도 출력 선호율 60.8%(비평 기반 정제) · 59.1%(보상 기반 학습).
- **지는 행 · 한계**: 절대 정확도는 여전히 낮은 도메인 존재 — IG4 초해상도 **58.0%**(Seed 54.0) · AR2 연구 생성 60.0%(테스트 30쌍). 결정적 쌍 기준이라 동률 쌍은 분모에서 빠짐. 테스트 그룹이 도메인당 30–200개로 작은 곳도 있음.
- **즉시 활용**: 부분적 — 영상 · 슬라이드 품질 자동 QA 루브릭 설계에 방법론 참고. 사람 선호 100쌍 수준의 데이터 필요.
- **대체 관계**: GEPA · SkillOpt · Meta-Harness 같은 프롬프트/스킬 최적화 기준선을 격상.
- **6개월 영향력**: "사람이 루브릭을 쓰는" 작업이 "사람이 선호 쌍을 주는" 작업으로 이동 — 품질 평가 자동화 설계의 방향 전환 근거.

## 관련 페이지
- [[Microsoft]] · [[Freehand]] · [[EnvOpt]] · [[요약자와-판정자-분리]] · [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2612.02431 · 코드 https://github.com/microsoft/EvalOpt
- 확인 범위: HF papers API(업보트) · GitHub API(★) 12-02 실측 / 표 1 · A4 · A6 · A7은 수집기 arXiv HTML 열람
- 신뢰도: ⭐⭐⭐ (up 46 · ★11)

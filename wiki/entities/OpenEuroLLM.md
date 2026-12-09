---
title: OpenEuroLLM
type: entity
domain: local-llm
tags: [entity, eu, sovereign-ai, foundation-model, openeurollm]
created: 2026-12-09
updated: 2026-12-09
sources: [prelude-base.md]
reliability: medium
---

# OpenEuroLLM

EU 공동 출자 컨소시엄 — 유럽 주권 오픈 파운데이션 모델 프로젝트. 첫 산출 [[prelude-base]](9B 베이스).

## 볼트 관측

- **[[prelude-base]]** (12-09 · dl30 5,830 · ♥196 볼트 HF API 실측 — 수집기 값 정확 일치 · Apache-2.0 · 생성 2026-07-20 · lastMod 2026-12-07 활성) — Leonardo(CINECA) **256노드 · GPU 1,024장**에서 **약 10조 토큰** 처음부터 학습한 9B 텍스트 전용 베이스.
- 🏆 **투명성 극대**: 중간 체크포인트 · 학습 데이터 · 설정 · **W&B 학습 로그까지 공개** — 볼트가 관측한 파운데이션 모델 공개 범위의 상한선 사례.
- 🏆 **[[Qwen]] 구조 호환**(36층 · 은닉 4096 · 시퀀스 262,144 · 자체 262k 토크나이저) — 주권 AI가 독자 구조 대신 Qwen 생태계에 합류: 생태계 표준의 견인력 관측.
- 35개 유럽 언어(데이터 80%는 영어·수학·코드) · instruct 판은 작업 중 — **completions 전용**임을 카드가 명시(미완성 고지).

## 관측 패턴

- dl 5,830 = 초기 단계 — "주권 AI의 실제 사용량"을 추적할 수 있는 계수기 후보. 유럽 국가별 채택이 늘면 dl이 어떻게 오르는지가 다음 관측점.

## 관련 페이지
- [[prelude-base]] · [[Qwen]] · [[local-llm]] · [[자기제한-명시]](미완성 고지 성격)

## 🔄 2026-12-09
- 등재일. 소스 1건([[prelude-base]]).

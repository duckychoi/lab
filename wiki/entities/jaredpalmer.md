---
title: jaredpalmer
type: entity
domain: local-llm
tags: [entity, developer, slm, decision-model]
created: 2026-12-08
updated: 2026-12-08
sources: [kev.md]
reliability: medium
---

# jaredpalmer

개인 개발자(GitHub org `jaredpalmer`). 볼트 최초 등재(12-08 배치).

## 볼트 관측 (GitHub API 실측 2026-12-08)

- **[[kev]]** (12-08 · ★10,499 정확 일치 · Apache-2.0 · 생성 2026-09-17 · push 12-03) — 예/아니오·객관식·점수 질문에 보정된 확률로 답하는 소형 "결정 모델" 패밀리 4종(0.8B·4B·9B·27B), Qwen3.5/3.8 기반 직접 학습 · 로컬 실행(CUDA · MLX). 호스팅 모델 Jev와 같은 API — TypeSafe 제품과 SDK 호환.

## 관찰

- 🏆 README가 **"Jev의 학습 데이터를 몰라 통제된 비교가 아님"**을 스스로 명시 + MMLU-Pro 열세(Kev-27B 0.675 vs Jev 0.840) 병기([[자기제한-명시]] 긍정) — 개인 개발자 페이지에서 채점 체계 한계 자인.
- 배포 위생: `pip install kev`는 PyPI의 **다른 패키지** (이름 충돌 — 소스 설치 필요) — [[파생표기-함정]]류 설치 함정 고지가 README에 있음.
- Kev-27B는 가중치 51GB로 80GB GPU 필요 — 실사용 범위는 4B(32GB 맥).

## 관련 페이지
- [[kev]] · [[Qwen]] (백본) · [[자기제한-명시]] · [[파생표기-함정]] · [[local-llm]]

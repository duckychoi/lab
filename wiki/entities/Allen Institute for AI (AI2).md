---
title: Allen Institute for AI (AI2)
type: entity
domain: ai-news
tags: [ai-news, organization, research-lab, open-source, allenai]
created: 2026-07-02
updated: 2026-12-07
sources: [olmocr.md, olmicro-2.7b-base.md, DR-Tulu-2.md]
reliability: high
---

# Allen Institute for AI (AI2)

> [!insight] 핵심 인사이트
> 폴 앨런이 설립한 비영리 AI 연구소로, **완전 개방(오픈 웨이트·오픈 데이터·오픈 코드)** 노선을 일관되게 밀어붙이는 몇 안 되는 대형 기관. OLMo(오픈 LLM)·Molmo·Dolma 등 "재현 가능한 오픈 AI"를 표방한다. 이 위키에는 [[olmocr]](PDF→LLM 학습용 텍스트 선형화 OCR)로 등장 — AI2가 붙으면 *벤치 공개 + 관대한 라이선스(Apache 2.0 등)* 가 기본이라 신뢰도 가점 요인.

## 관련 소스
- [[olmocr]] — 문서→클린 텍스트/마크다운 OCR 툴킷 (Apache 2.0)

## 🔄 2026-12-03
- 🆕 **[[olmicro-2.7b-base]]** 등재 — Gated DeltaNet:어텐션 4:1 하이브리드 2.7B 베이스(275M–2.7B 5종 스위트) · Apache-2.0 · **데이터(Dolma 3)·코드·중간 체크포인트 638개·옵티마이저 상태 전량 공개** — "모델"이 아니라 "학습 동역학 연구 기반"을 공개하는 Ai2 노선의 연장. dl30 10,640 · GitHub ★272. 약점 자인(독해 강/수학·코드 약 — [[자기제한-명시]] 긍정).

## 관련 페이지
- [[MinerU]]
- [[ai-news]]

## 원본
- 조직: Allen Institute for AI (allenai), 비영리 AI 연구소
- 노선: 오픈 웨이트·오픈 데이터·재현성
- 신뢰도: ⭐⭐⭐ (검증된 오픈 AI 연구 기관)

## 🔄 2026-12-07
- 🆕 **[[DR-Tulu-2]]** (arXiv 2612.02821 · 12-01 게재 · 12 저자) — 딥리서치 에이전트를 자동 생성 시뮬 검색 환경에서 순수 RL로 학습(DR-Anything 환경 생성기): 롤아웃당 검색 대기 233배 · API 비용 260배 감소, 라이브 웹 대비 성능 차 없음 주장. Qwen3.5-4B만으로 오픈 딥리서치 10벤치 중 9개 1위(평균 49.3) — 단 Qwen3.5-397B −0.9 · GPT-6.1-sol −18.6. 코드 github.com/allenai/dr-tulu2 ★80. 초록 "on par"는 −0.9 뭉갬([[자기제한-명시]] 반대 9번째 — 본문은 정확).

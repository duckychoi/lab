---
title: Baidu (ernie-research)
type: entity
domain: local-llm
tags: [entity, company, china, ernie, unified-multimodal]
created: 2026-12-03
updated: 2026-12-07
sources: [Beers.md, Unlimited-SVG.md, ERNIE-5.5-Flash-Preview.md, PaddleOCR-VL-1.8.md]
reliability: high
---

# Baidu (ernie-research)

중국 검색/AI 기업. 볼트 최초 등재(12-03 배치). HF 조직 **ernie-research** (ERNIE 계열 연구팀).

## 볼트 관측

- **[[Beers]]** (arXiv 2612.03216 · 12-03 페이지 1위 · 업보트 59) — Qwen3-VL-4B 백본 재사용 + 0.5B 픽셀 헤드 통합 멀티모달 모델. 코드 ernie-research/Beers ★21 · Apache-2.0 · 논문 2일 전 레포 생성.
- 🆕 **[[Unlimited-SVG]]** (12-05 · HF baidu · dl30 23,118 볼트 실측 · MIT · GitHub ★2,694) — ERNIE **멀티모달팀** · DeepSeek-OCR DeepEncoder 재활용(2048² → 토큰 1,024) + MoE 3.3B(활성 ~0.5B)로 1만+ 토큰 SVG 코드 생성. 🔴 카드 벤치 0건.
- 🆕 **[[ERNIE-5.5-Flash-Preview]]** (12-05 · HF baidu · dl30 12,485 볼트 실측 · Apache-2.0) — 280B MoE(활성 14B) · 1M 컨텍스트 에이전트 모델 **사후학습 중간 체크포인트**. HCA 128:1 KV 압축 + MXFP4 전문가 + DSpark 드래프트 헤드. 🏆 "학습 미완료" 선제 고지 + 지는 행 카드 공개([[자기제한-명시]] 긍정).
- 🎯 **12-05 관측 — 조합 출하 패턴**: 같은 날 범용 에이전트 백본(280B) + 특화 모델(SVG 3.3B) 2건 동시 도착. 12-03 등재(소스 1건) → **2일 만에 소스 3건** — HF 조직 단위 선발이 조직의 출하 리듬을 잡아낸 첫 사례.

## 관련 페이지
- [[Beers]] · [[Unlimited-SVG]] · [[ERNIE-5.5-Flash-Preview]] · [[Qwen]] (Beers 기반 백본 제공) · [[DeepSeek-OCR]] 계열 인코더([[Unlimited-SVG]]) · [[local-llm]]

## 🔄 2026-12-07
- 🆕 **[[PaddleOCR-VL-1.8]]** (PaddlePaddle 조직 · dl30 19,160 볼트 실측 · Apache-2.0) — 0.9B 문서 파서 + PP-DocLayoutV4 레이아웃(왜곡 보정 · 읽기 순서). Baidu의 문서 AI 트랙(ERNIE 언어 축과 별개) — 한국어 포함 17개 언어 벤치 표 공개. 🔴 카드 TODO 4개 잔존(공식 카드 미완성) · 차트·도장·왜곡 보정은 기본 꺼짐(벤치는 켠 상태)을 명시.

---
title: Mistral AI
type: entity
domain: ai-news
tags: [ai-news, entity, mistral, open-weights, llm, time-series]
created: 2026-10-26
updated: 2026-10-26
sources: [Mistral-Medium-3.5-128B.md, Timestral-209M.md]
reliability: medium
---

# Mistral AI

> [!insight] 왜 엔티티를 만드나
> 볼트에서 소스 **2건**([[Mistral-Medium-3.5-128B]] · [[Timestral-209M]])이 됐다. 🎯 **LLM 회사가 시계열 파운데이션 모델([[시계열-예측-파운데이션-모델]])로 들어왔다** — Amazon(Chronos)·Google(TimesFM)·Salesforce 계열에 이어 프론티어 LLM 랩의 시계열 진입.

## 관찰
- 🔴 **라이선스 패턴**: Timestral 의 "Modified MIT" 는 **회사 월매출 $20M 초과 시 권리 없음** 조항(파생물 포함) — 이름이 MIT 인데 MIT 가 아니다. 라벨만 읽으면 [[한정어-탈락]] 이 일어난다.
- 📊 Timestral 패밀리 4종(5M/28M/123M/209M) 30일 dl 합 24,972 (2026-10-26 실측). 123M→209M 이득이 GIFT MASE 0.001 ⇒ [[수확체감-변곡점]] 후보.

## 관련 페이지
- [[Mistral-Medium-3.5-128B]] · [[Timestral-209M]] · [[시계열-예측-파운데이션-모델]] · [[ai-news]]

## 🔄 2026-12-08
- 🆕 [[Mistral-Multimodal-Embed-1B]] (12-08 · dl30 8,338 · ♥789 — 볼트 HF API 실측 정확 일치 · Apache-2.0 · 비게이트 · 생성 11-18 · 수정 12-01 · 코드명 Clipstral) — 이미지·영상·다국어 텍스트를 하나의 1,024차원 공간에 임베딩하는 1.24B 듀얼 인코더(비전 ViT 409M + 시공간 50M + 텍스트 783M). 🏆 벤치(카드 — 37 벤치 · 4B 이하 13모델): 이미지 검색 R@1 **80.2(1위)** · 영상 검색 **64.0(1위)** · 이미지 분류 79.2(2위) · 영상 분류 57.0(2위) · XM3600 36개 언어 59.7 — 8B급 Qwen3-VL-Embedding-8B(82.7·66.2)에는 열세 병기([[자기제한-명시]] 긍정). 범위 한계 자인: 약 1분 이내 영상 · 이미지+텍스트 결합 입력 불가 · **문서·OCR·코드 대상 외** · trust_remote_code 필요. 이미지 원본 해상도·비율 유지(224–1036px) · 영상 16프레임 · CPU float32 테스트됨. 📌 Mistral 축 확장: LLM(3.5) → 시계열(Timestral) → **멀티모달 임베딩** — 프론티어 랩 중 임베딩을 오픈 가중치로 내는 소수 축. 볼트 임베딩 관측([[embeddinggemma-2-GGUF]] 한국어 1회 측정 대기)과 이어질 교차 비교 대상.

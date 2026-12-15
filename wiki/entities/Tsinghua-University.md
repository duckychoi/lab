---
title: Tsinghua-University
type: entity
domain: ai-news
tags: [entity, university, research, china, video-generation]
created: 2026-12-08
updated: 2026-12-15
sources: [Vidu-S3.md, AuxGeoWAM.md]
reliability: medium
---

# Tsinghua-University

중화인민공화국 칭화대학교. 볼트 최초 등재(12-08 배치) — 소속 표기 기준.

## 볼트 관측

- **[[Vidu-S3]]** (12-08 · HF 데일리 12-08 1위 · 업보트 124 · arXiv 2612.05429 게재 12-03) — 실시간 인터랙티브 영상 생성·편집·코드 기반 게임 3모델(S3-Avatar · S3-Editing · S3-Game). 🏆 [[코드-중간표현]] 축 — S3-Game은 에이전트가 게임 코드를 작성·갱신하고 저품질 RGB를 스트리밍 모델이 스타일 렌더링. 코드는 [[Shengshu-Technology]](shengshu-ai) 조직 저장소 — 대학 표기 + 기업 코드 배포 조합. 가중치 GensPI/Vidu-S3는 12-07 공개 예고 직후(dl 0).

## 관찰

- ⚖️ 소속 표기만으로 연구 주도권을 단정할 수 없다 — "Tsinghua University 소속" + 기업(shengshu-ai)이 코드·가중치를 보유하는 산학 구조. 후속 소스에서 저자 소속 비중 확인 필요.
- 1080p 실시간 주장은 다중 GPU 텐서 병렬 전제([[한정어-탈락]] "consumer GPUs" 기종 미기재 — 판정 대기).

## 🔄 2026-12-15 — [[AuxGeoWAM]] 2번째 소스: 이번엔 코드도 없다
- 🆕 **[[AuxGeoWAM]]** (업보트 30 · arXiv 2612.21728 · **코드 미공개**) — WAM 정책에 XYZ 포인트맵 디노이징 보조 DiT 브랜치를 학습 감독으로만 붙이고 추론 시 제거(비대칭 어텐션으로 정책이 기하 토큰을 읽지 못하게 차단). LIBERO 99.25% · RoboTwin 2.0 93.17% · LIBERO-Plus +6.35%p(무적응) · 실로봇 75.0%(베이스라인 +22.5%p) — **전부 초록 인용**. 📌 [[VLA]] 축: 11-10 [[DexForesight]]("3D 월드모델은 학습 때만, 배포는 RGB 정책만")의 동형 구조.
- ⚖️ 12-08 [[Vidu-S3]]는 "대학 표기 + 기업(shengshu-ai) 코드·가중치 보유" 산학 조합이었으나, AuxGeoWAM은 **코드·가중치 전무** — 같은 대학 표기라도 공개 경로가 정반대. 볼트 소스 2건으로는 저자 소속 비중 판단 불가(12-08 관찰 유지 · 신뢰도 medium 유지).

## 관련 페이지
- [[Vidu-S3]] · [[Shengshu-Technology]] · [[코드-중간표현]] · [[AI-영상-생성-2026]] · [[ai-news]]

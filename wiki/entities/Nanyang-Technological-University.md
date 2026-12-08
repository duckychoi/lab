---
title: "Nanyang Technological University (MMLab@NTU)"
type: entity
domain: ai-news
tags: [ai-news, entity, org, university, mmlab-ntu, hf-paper]
created: 2026-11-25
updated: 2026-11-25
sources: [Embo-Harness.md, ViDecide.md, ACAP.md, S-Mind.md]
reliability: high
---

## 개요
HF 조직 `mmlab-ntu`(MMLab@NTU) + 대학 조직 `NanyangTechnologicalUniversity`. 볼트 소스 4건 — **하루 배치 4편은 볼트 대학 조직 최다 기록 수준**:
- [[Embo-Harness]] (arXiv 2611.31201 · 업보트 52→99 · 프런티어 모델 무학습 로봇 정책 하네스)
- [[ViDecide]] (arXiv 2611.26389 · 업보트 30→43 · 영상 확산 단계별 계획)
- [[ACAP]] (arXiv 2611.31205 · 업보트 49→50 · 로봇 비동기 에이전트 팀 · 11-25 1위)
- [[S-Mind]] (arXiv 2611.28649 · 업보트 31→32 · 공간지능 토큰 학습)

## 관찰
- 4편의 공통축: **"범용 모델을 물리/공간 문제에 접붙이는 방법"** — 로봇 하네스 · 영상 계획 · 에이전트 오케스트레이션 · 공간 토큰. 생성 모델 자체 개발보다 **접합(harness · stitching · LoRA)** 연구에 집중하는 랩의 포트폴리오.
- 저자 수가 크다(15 · 7 · 6 · 15) — 멀티랩 협업 구조. 후속 논문 추적 가치 있는 조직.

## 관련 페이지
- [[Embo-Harness]] · [[ViDecide]] · [[ACAP]] · [[S-Mind]] · [[slam-3dgs]] · [[하네스-설계-축]]

## 🔄 2026-12-08
- 🆕 [[UniGaussianGPT]] (arXiv 2612.07585 · 업보트 27 · 12-08 페이지 5위 · 게재 12-04 — 볼트 arXiv XML 실측 일치) — NTU · 코드 AresCheah/UniGaussianGPT ★16. 3D 가우시안 실내 장면을 자기회귀로 한 칸씩 생성하며 동시에 각 칸의 의미 범주를 예측하는 통합 모델(토큰 추가 없이 셀별 판독 헤드). 가구를 개별 에셋으로 조립 — 가려진 면이 비지 않음 · 객체 단위 편집. 주장: 3D-FRONT 보류 청크 480·20클래스 의미 분할 최고 + 생성·완성(FID)·레이아웃 일관성 최고 + 의미 학습이 생성 레이아웃 개선(절제 실험). 🏆 [[AI-3D-생성]]·[[3DGS]] 축 — "이해(의미)와 생성을 한 자기회귀 스트림에" [[PokéWorld]]("이해+생성 통합" 영상판)와 같은 방향의 3D 판. ⚠️ 평가가 **3D-FRONT 합성 실내 한 데이터셋 한정** — 실스캔·실외 일반화 근거 없음 · 비교 대상(GaussianGPT·WorldGrow)은 다른 데이터 구성 학습판([[비매칭-비교]] 성격) · 구체 표 수치 미추출. 📌 NTU 패턴 유지: "접합·통합" 연구 — 5번째 소스에서 **생성 모델 자체 개발**로 처음 축 확장.

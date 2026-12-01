---
title: "EponaX — 실차 배포용 월드-액션 주행 모델: 학습 때만 월드모델 보조 과제, 배포 시엔 궤적만"
type: source
domain: ai-news
tags: [ai-news, autonomous-driving, world-model, deployment, auxiliary-task]
created: 2026-12-01
updated: 2026-12-01
sources: [https://huggingface.co/papers/2611.35081]
reliability: medium
---

# EponaX — 실차 배포용 월드-액션 주행 모델 레시피

**URL**: https://huggingface.co/papers/2611.35081 (arXiv 2611.35081 · 게재 2026-11-25)
**지표(볼트 2026-12-01 API 실측)**: 업보트 **112** (수집기 11-30 82 → +30 자연 드리프트 · 11-30 페이지 1위) · 소속 **HorizonRobotics** · githubRepo `GarlicBa/EponaX` ★ **9** (TypeScript — 프로젝트 페이지 · 라이선스 미기재 · 11-20 생성) · 저자 15명

## 핵심 인사이트
> [!insight] **월드모델은 학습 시 다리이고, 배포 시 짐이다**
> 6카메라 관측을 압축 다시점 표현으로 바꾸고, **학습 때만** 미래 외관 · 기하 · 의미를 예측하는 보조 과제로 백본에 장기 동역학을 학습시킨 뒤 **배포 시엔 궤적 경로만 남긴다** — 월드모델 헤드는 추론 그래프에서 떼어낸다. 약 35K 시간 실주행 데이터. 초록: NAVSIM v1 PDMS 91.9(GRPO 전) → **92.5**(후) · v2 navtest EPDMS 91.8 · navhard 48.3. 실차 4개 도심 경로 ≈240 km를 10 Hz로 주행, **100 km당 안전 개입 3–5회**.
> 🎯 **"보조 과제를 학습에 섞고 배포에선 제거"는 자율주행 밖으로 가져올 수 있는 배포 설계 패턴** — 추론 비용이 없는 이득이다(볼트 축 밖 도메인이지만 설계 참고 가치).

> [!warning] 지는 행 + 비대칭 비교 표 (수집기 arXiv HTML 본문 표 5 · 6 판독 인용)
> - v1 **EP(진척) 85.0/85.7 < PhysWAM 88.7 · ReCogDrive 87.3** · RL 없는 TTC 97.4 < DriveVA 98.7 · DAC 98.5 < DriveVLA-W0 99.1
> - v2 **EC(확장 승차감) 81.4/83.1 < PhysWAM 90.5 · ExploreVLA 86.8** · RL 없는 EP 87.4 < Auto-JEPA 90.5
> - 🔴 **입력 조건 비대칭**: EponaX는 카메라 6대(6C), 비교 대상 다수는 1대(1C) — 같은 조건 비교가 아닌 표다.
> - 인간 PDMS 94.8에는 아직 미달. **PDMS 92.5는 복합 지표라 위 구성 요소 열위를 평균이 접는다** → [[복합지표-분해]].

## 도메인별 추출 (ai-news)
- **신뢰도**: ⭐⭐⭐ — 업보트 112(11-30 페이지 1위) · HorizonRobotics 실차 데이터 · 본문 표 수치는 수집기 판독 인용(볼트 arXiv 직접 판독 0) · 코드 ★9는 프로젝트 페이지뿐
- **즉시 활용**: NO — 자율주행 도메인(볼트 4대 축 밖). 데이터 · 차량 · 규제가 전제.
- **6개월 영향력**: "학습 시 무거운 보조 과제, 배포 시 제거" 레시피 — 영상 생성 · 에이전트 도메인의 보조 과제 설계에 역수입 가능.
- **대체 관계**: [[JEPA]] 계열(Auto-JEPA가 비교군) — 예측 과제의 **학습/배포 분리** 지점이 다르다.
- **허와 실**: "실차 240 km 자율주행"은 실재하나 **안전 개입 3–5회/100km**가 같은 문장에 있다 — 개입률 없이 인용 금지.
- **액션**: star 단계 — 월드모델 보조 과제 패턴만 기억.

## 관련 페이지
- [[복합지표-분해]] — PDMS 복합점이 EP · TTC · DAC 열위를 접음
- [[HorizonRobotics]] — 소속 (🆕 엔티티 · HF 조직 실측)
- [[JEPA]] — 예측 과제 계열 비교군
- [[Diffusion-월드모델]] — 월드모델 축 대조
- [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2611.35081 · https://github.com/GarlicBa/EponaX
- 검증: 볼트 HF papers API(2026-12-01) 업보트 112 · githubRepo 일치 · publishedAt 11-25 일치 · GitHub API ★9(TypeScript · 라이선스 null). 본문 표 5·6 수치는 수집기 11-30 판독 인용
- 신뢰도: ⭐⭐⭐ (업보트 112 · 조직 실측 · 볼트 직접 본문 판독 0 · 코드는 프로젝트 페이지)

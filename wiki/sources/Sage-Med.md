---
title: Sage-Med — 의료 멀티모달 35B-A3B, 초록의 "comparably"가 본문 표와 어긋난 사례
type: source
domain: ai-news
tags: [ai-news, medical-mllm, evaluation, grounding, self-limiting, moe]
created: 2026-11-30
updated: 2026-11-30
sources: []
reliability: medium
---

# Sage-Med — 의료 멀티모달 35B-A3B + 238 임상 과제 평가

**URL**: https://huggingface.co/papers/2611.34575 (arXiv 2611.34575)
**지표(볼트 2026-11-30 API 실측)**: 업보트 **87** (수집기 11-29 85 → +2) · 소속 **Shanghai AI Laboratory** · 저자 108명 · githubRepo `Sage-Med/Sage-Med-Preview` ★ **34** (수집기 29 → +5) · 라이선스 미확인

> [!insight] 핵심 인사이트 — **진단이 기여보다 가치 있다**
> 68개 멀티모달 모델 비교에서 **의료 특화 MLLM은 11개 핵심 범주 전부와 45개 중 43개 벤치에서 범용 모델보다 낮다.** 모델을 키우거나 추론 모드를 켜도 주로 텍스트만 좋아지고 이미지 지각은 그대로(지각 22 벤치 평균 48.09 vs 47.55). 이 결함 진단을 바탕으로 3.227억 후보 레코드 큐레이션 → 의료 사전학습 → 단계별 SFT → 적응형 RL로 Sage-Med-Preview(35B 총 · 3B 활성).
> 🎯 **"의료 특화 모델이 범용보다 낫다"는 통념을 표로 반증한 것이 이 논문의 실질 기여다** — Sage-Med 자체는 그 반증의 균형을 맞추는 시도다.

> [!warning] 🔴 [[자기제한-명시]] 반대 사례(경미) — 초록의 "comparably"와 본문 표 1의 어긋남
> **초록**: *"시각 그라운딩에서 GPT-6.2-Sol과 비슷(comparably)"*
> **본문 표 1**: MedSG-Bench ACC@.5 **30.74 vs GPT-6.2-Sol 64.25** · mIoU **31.73 vs 58.83** · ACC@.7 **16.93 vs 52.95** — **2배 가까이 진다.**
> 📌 [[S-Mind]] (11-25)에 이은 **[[자기제한-명시]] "초록-본문 비대칭" 유형 2번째 사례** — 은폐가 아니라 선택적 서술이지만 초록만 읽으면 우위를 과대평가한다. 그 밖의 지는 행: MMMU-Med 78.00 vs 88.67 · MMMU Pro-Med 10지선다 48.25 vs 80.42 · GMAI-MMBench val 70.07 vs 74.48 · VQA-RAD 76.50 vs 79.60.

## 도메인별 추출 (ai-news)

- **신뢰도**: ⭐⭐ 업보트 87 · ★34 Preview 단계 · **본문 표 수치는 수집기 판독 인용**(볼트 arXiv 직접 판독 0) · 초록 수치(공개 멀티모달 31개 평균 58.26 vs Hulu-Med-235B-A22B 50.99 · Intern-S2-Preview 52.24)는 초록 문자열
- **즉시 활용**: NO — 의료 영상 판독 · 보고서 생성 **연구용 기준선**. 그라운딩 · 고난도 지식 문항은 프런티어 범용 모델(GPT-6.2-Sol)이 크게 앞선다.
- **6개월 영향력**: "도메인 특화 소형 모델이 범용 프런티어를 이긴다" 주장의 **반례 데이터셋**(238 과제)이 남는다 — 특화 모델 평가 시 이 표가 비교 기준이 된다.
- **대체 관계**: 의료 특화 MLLM 라인업(Hulu-Med 등)의 **벤치 재정렬** 촉발. 프런티어 범용 대체는 아직 아님.
- **허와 실**: 평균 수치(58.26%)는 실재하나 **그라운딩 열위가 평균에 묻힌다** — [[복합지표-분해]]: 31 벤치 평균이 MedSG 30.74를 접는다.
- **액션**: star 단계 — 의료 도메인 진입 시에만 재방문.

## 관련 페이지
- [[자기제한-명시]] — 초록-본문 비대칭 2번째 사례 ([[S-Mind]] 후속)
- [[복합지표-분해]] — 평균이 그라운딩 열위를 접음
- [[Shanghai-AI-Laboratory]] — 소속 (🆕 엔티티)
- [[VibeVideoAgent]] — 같은 배치 초록-본문 비대칭 사례
- [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2611.34575 · https://github.com/Sage-Med/Sage-Med-Preview
- 검증: 볼트 HF papers API(2026-11-30) 업보트 87 · githubRepo 일치 · GitHub API ★34. 본문 표 수치는 수집기 11-29 판독 인용(표 1 MedSG 3수치)
- 신뢰도: ⭐⭐ (업보트 87 · 볼트 직접 본문 판독 0 · 라이선스 미확인)

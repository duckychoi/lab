---
title: "MarrBench — 고전 비전 54과제를 도구 차단 하에 재평가: 인식보다 픽셀 윤곽이 병목 (arXiv 2611.38006)"
type: source
domain: ai-news
tags: [ai-news, arxiv, benchmark, vision, agents, evaluation]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/papers/2611.38006]
reliability: medium
---

**HF 업보트**: 61(볼트 12-02 실측 — 수집기 55 보고, 정상 증가) · 하니스 코드 OceanMind-Lab/MarrBench ★19(수집기) · 소속 HKUST · 게재 2026-11-22

## 핵심 인사이트
> [!insight] "멀티모달 모델이 이미지를 정말 보는가"를 재려면 결과 맵을 이미지 없는 컨테이너에서 재실행해야 한다
> 에지 검출 · 분할 · 표면/조명 분리 · 가림 추론 · 모션/대응 · 복원 · 레이아웃 · 과학 이미지 8계열 54과제. 이미지는 모델 비전 인코더로만 들어가고, 결과 맵은 에이전트가 쓴 프로그램을 이미지 없는 컨테이너에서 재실행해 채점 → Canny · SAM 같은 도구로 대신 푸는 경로를 차단.

## 도메인별 추출 (ai-news)
- **신뢰도**: up 61 · ★19 · HKUST. 표 3은 수집기 arXiv HTML 열람.
- **수치(표 3, 0–100)**: Gemini 4 Argon 65.2 [95% CI 56.3–73.9] · Claude Opus 5.5 60.2 · GPT-6.1 Sol 60.2 [51.3–69.2] · Qwen3.8-Max 37.8 · GLM-5.3-Flash 28.9 · Kimi K3 27.1 · Grok 4.7 24.0 · DeepSeek V4 Flash 12.1.
- **핵심 발견**: 모든 모델이 같은 과제에서 **거친 체크포인트 점수가 픽셀 수준보다 14.0–36.4점 높음** — 인식(무엇이 어디 있는가)보다 픽셀 단위 윤곽 그리기(어떻게 그리는가)가 병목.
- **지는 행**: 1위 Gemini의 CI가 2위권 CI와 크게 겹침(통계적 단독 1위 아님). 계열별 가림 추론 HID 46.5 < GPT 48.7 · Claude 47.2, 모션 MOT 62.5 < Claude 64.6, 인식/복원 REC 60.5 < GPT 73.6, 표면 SUR 58.4 < GPT 62.4. MiMo-V2.6-Pro는 EDG 1.5 · LAY 9.3으로 계열 편차 극단 → [[복합지표-분해]].
- **즉시 활용**: 부분적 — 비전 에이전트 모델 선택 참고 지표. 하니스 공개(★19)라 직접 재실행 가능.
- **6개월 영향력**: "이미지를 비전 인코더로만 주는" 평가 설계가 멀티모달 벤치의 표준 방향이 될 가능성. 도구 차단 없는 벤치 점수는 과대폰치라는 해석 프레임을 제공.

## 관련 페이지
- [[EmbodiedExploreGym]] · [[복합지표-분해]] · [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2611.38006 · 하니스 https://github.com/OceanMind-Lab/MarrBench
- 확인 범위: HF papers API(업보트) 12-02 실측 / 표 3은 수집기 arXiv HTML 열람
- 신뢰도: ⭐⭐⭐ (up 61 · ★19)

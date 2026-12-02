---
title: "Sage-Interaction — 전이중 음성·비디오 대화에서 긴 작업을 백엔드에 위임하는 옴니 모델, FD-Bench 80.73 · 지연 1.29초 (arXiv 2612.02084)"
type: source
domain: ai-news
tags: [ai-news, arxiv, voice-assistant, delegation, realtime, multimodal]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/papers/2612.02084]
reliability: medium
---

**HF 업보트**: 51(볼트 12-02 실측 = 수집기 일치) · 코드 InternLM/Sage-Interaction ★93(볼트 12-02 실측 — 수집기 ★97 · GitHub 스타는 unstar로 감소 가능하지만 1일 −4도 기록 가치 있음) · 소속 [[Shanghai-AI-Laboratory]](InternLM) · 게재 2026-12-01 · **MiniCPM-o 4.5에서 초기화**(아키텍처 변경 없는 후학습)

## 핵심 인사이트
> [!insight] 음성 비서가 "기다려 주세요" 없이 긴 작업을 백그라운드에 넘기는 구조의 오픈 레퍼런스 — 단 비디오 축에서는 7개 중 3개에 진다
> 실시간 프런트엔드가 사용자와 계속 말하면서 `<|delegate|>` 토큰으로 긴 작업(여행 계획 · 과학 계산 · 타이머)을 백그라운드 모델에 넘기고, 결과를 대화 중에 끼워 넣는다. 역할극 멀티에이전트 합성 위임 데이터 17.6k + 환경 롤아웃 8.0k, 오디오는 조밀 · 비디오는 희소하다는 점을 반영한 비대칭 감독 목표.

## 도메인별 추출 (ai-news)
- **수치(표 2)**: FD-Bench V1.5 평균 **80.73**(Moss-Live 79.28 · Realtime-Venus-Omni 78.84 · GPT-Realtime-2.1 36.36), 턴테이킹 지연 1.29초; Daily Delegation F1 80.47 · TimeSpeak F1 85.96 · 발화 시작 지연 1.02초(GPT-Realtime-2.1 0.92초보다 느림).
- **지는 행**: 턴테이킹 TOR 84.87(폐쇄형 98–100) · 배경 음성 후 재개 61.00(Moss-Live 88.33) · Llama Questions 83.73(GPT-Realtime-2.1 91.00), **비디오 7개 중 3개에서 Realtime-Venus에 짐**(StreamingBench 69.1 vs 70.2 · Daily-Omni 80.1 vs 81.3 · WorldSense 52.9 vs 54.0).
- **허와 실**: 초록 "leading open-source video models" ↔ 본문 결론 "leads … on four of seven" — 초록 선택적 표현([[자기제한-명시]] 반대 사례 성립). 반면 한계절은 "지연이 1초 위에 묶여 있다"를 스스로 인정.
- **즉시 활용**: NO — 가중치 공개 여부는 수집에서 미확인.
- **6개월 영향력**: 위임형 실시간 인터페이스(`<|delegate|>` 특수 토큰 패턴)는 음성 · 멀티모달 에이전트 제품 설계의 재사용 가능한 구조.

> [!question] 가중치 공개 여부 미확인
> 수집에서 가중치 공개 여부를 확인하지 못함 — InternLM/Sage-Interaction(★93)의 releases · 파일 확인이 후속 과제.

## 관련 페이지
- [[Shanghai-AI-Laboratory]] · [[LoopTitan]] (같은 기관) · [[자기제한-명시]] · [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2612.02084 · 코드 https://github.com/InternLM/Sage-Interaction
- 확인 범위: HF papers API(업보트) · GitHub API(★) 12-02 실측 / 표 2 · 비디오 표 · 8장 한계는 수집기 arXiv HTML 열람
- 신뢰도: ⭐⭐⭐ (up 51 · ★93)

---
title: "LoopTitan — 루프형 MoE 이득의 분해: 재방문이 아니라 모양·옵티마이저·추가 연산 (arXiv 2611.34821)"
type: source
domain: local-llm
tags: [local-llm, ai-news, arxiv, moe, looped-transformer, scaling, ablation]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/papers/2611.34821]
reliability: medium
---

**HF 업보트**: 102(볼트 12-02 실측 — 수집기 62 보고, +40/1일 정상 증가) · 코드 datamllab/LoopTitan ★195(수집기) · 소속 [[Shanghai-AI-Laboratory]] · 게재 2026-11-25

## 핵심 인사이트
> [!insight] "같은 층을 다시 돌리는" 아키텍처의 이득은 재방문 자체가 아니라 네트워크 모양·옵티마이저 상호작용·추가 연산에서 나온다
> 재방문 없는 대조군으로 분해한 반증형 연구. 1.3B 저장 파라미터 · 5B 토큰 AdamW에서 모양 변경 −4.5 mBPB · 레이아웃+잔차 스케일 −2.6 · **재방문 +0.7(오히려 손해)**. 재방문 고유 이득은 최적 조건(3.0B · 12B 토큰 · Muon)에서도 1.1 mBPB(3시드 일관) — 같은 파라미터·연산의 더 깊은 표준 MoE가 그 이득의 90.2%(−10.4/−11.5)를 가져감.

## 도메인별 추출 (local-llm)
- **실용성**: 17개 사전학습 모델 공개(★195). 실무 효용은 "루프형 아키텍처 논문 수치를 읽을 때 모양 · 옵티마이저 통제 여부를 먼저 확인하라"는 체크리스트 — 소형 오픈모델 설계 관점에서 바로 쓸 수 있음.
- **트레이드오프**: 잔차 스케일은 "재방문 층의 학습률을 낮추는 효과"임이 증명됨 — AdamW에선 도움, 층별 스텝이 고른 Muon에선 사라짐. 연산 추가(1회 재방문 −11.5 mBPB)는 전문가 2배 확장(−9.3)보다 크지만 표준 MoE가 대부분 대체.
- **메모리 아키텍처**: 파라미터 재방문(가중치 공유) 방식 — KV/외부DB 메모리와 무관한 "연산 재사용" 축.
- **오픈소스 구현체**: datamllab/LoopTitan(★195).
- **한계(자기 명시)**: 1.3B/3.0B · 최대 24B 토큰 · **손실(mBPB)만 측정 — 다운스트림 과제 평가 없음**. 본문이 "다운스트림 · KV 공유 · 기존 모델 루프화의 가치는 미해결"이라고 스스로 명시.

> [!insight] 예측 사전등록(preregistration) — [[자기제한-명시]] 긍정 + 신유형
> 예측을 GitHub 이슈로 사전 등록한 뒤 검증 — "결과를 먼저 보고 서사를 만드는" 패턴에 대한 절차적 방어. 볼트 관측 기준 최초 유형으로 [[자기제한-명시]] 확장 기록.

> [!note] 업보트 드리프트 방향 정상
> 수집기 62 → 볼트 102(+40/1일) — 증가 방향이라 정상. 같은 배치의 MeT(87→41) · Paintress(72→60) 감소 드리프트와 대비되는 정상 케이스.

## 관련 페이지
- [[Shanghai-AI-Laboratory]] · [[Sage-Interaction]] (같은 기관 후속 수록) · [[LatentLoop]] · [[LoopForge]] · [[자기제한-명시]] · [[local-llm]]

## 원본
- 출처: https://huggingface.co/papers/2611.34821 · 코드 https://github.com/datamllab/LoopTitan
- 확인 범위: HF papers API(업보트) 12-02 실측 / 표 1 · 그림 4 수치는 수집기 arXiv HTML 열람
- 신뢰도: ⭐⭐⭐ (up 102 · ★195)

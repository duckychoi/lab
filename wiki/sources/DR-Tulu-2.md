---
title: "DR Tulu 2 — 딥리서치 에이전트를 자동 생성 시뮬 검색 환경에서 순수 RL: 4B로 오픈 딥리서치 10개 벤치 중 9개 1위 (Ai2)"
type: source
domain: ai-news
tags: [ai-news, deep-research, rl, simulated-environments, agent, sim-to-real, arxiv, self-limiting]
created: 2026-12-07
updated: 2026-12-07
sources: [https://huggingface.co/papers/2612.02821]
reliability: medium
---

# DR Tulu 2 — arXiv 2612.02821

**URL**: https://huggingface.co/papers/2612.02821
**지표**: 업보트 26(12-04 페이지 15위 · 12-05·12-06 주말 페이지 0편) · arXiv 원제 *"DR Tulu 2: Scaling Simulated Environments for Deep Research Agents"* · 소속 **Ai2** · 저자 12명 · 코드 github.com/allenai/dr-tulu2(★80) · 게재 2026-12-01

## 핵심 인사이트
> [!insight] **"웹을 학습 환경에서 빼버렸는데 성능이 안 떨어졌다" — RL 환경의 병목은 웹이 아니라 검색의 어려움이었다**
> DR-Anything이 문서 묶음 + 소수 시드로 질문·검증기를 합성하고, 에이전트가 낼 법한 쿼리의 웹페이지를 미리 수집해 로컬 코퍼스를 확장 → 일반 웹·금융·과학 3개 시뮬 환경. 그 결과 롤아웃당 검색 대기 **233배 · API 비용 260배 감소**, 그리고 라이브 웹 학습과 성능 차이 없음(sim-to-real 격차 없음 주장). SFT·교사 증류 없이 **Qwen3.5-4B 순수 RL**만으로 본문 표 1(라이브 웹·자체 재평가·HF 차단) 평균 **49.3** — 이전 최강 오픈 에이전트 Tongyi-DR+요약기 39.6(BrowseComp 44.6 · FinSearchComp 57.8 · FrontierScience-Research 39.0 · GAIA 78.7). 🏆 역설적 분석까지 포함: **약한 검색기(BM25)로 학습해야 에이전트가 더 끈질기게 검색한다** — 환경이 쉬우면 정책이 게을리된다는 RL 환경 설계 원칙의 실증.

> [!warning] **지는 칸** — "9/10"의 나머지 1칸과 프런티어 격차
> BC-Plus 53.1 < Tongyi-DR+요약기 53.6 · 평균 49.3은 Qwen3.5-397B 50.2보다 **0.9 낮음**(초록은 "on par" 표현) · GPT-5 52.0 · GPT-6.1-sol 67.9엔 크게 못 미침. 🟡 **초록 "on par with ~100× models"의 표현과 본문 수치의 정합성** — [[자기제한-명시]] 판정 대기 (본문은 "within 0.9 points"로 정확).

## 도메인별 추출 (ai-news)
- **신뢰도**: 업보트 26 · Ai2(Tulu 계열 기존 신뢰 조직) · 저자 12명 · **코드 공개**(allenai/dr-tulu2 ★80) · 표 1 수치는 수집기 HTML 판독 인용(볼트 본문 직접 판독 미실시).
- **즉시 활용**: 조건부 YES — 시뮬 환경 생성 파이프라인(DR-Anything)은 코드 공개라 자체 에이전트 RL 실험의 환경 구축법으로 참고 가능. 4B 모델 자체는 볼트 관심(에이전트 코딩)과 다른 축.
- **6개월 영향력**: "웹 검색 에이전트 RL은 비용 때문에 못 한다"의 제약이 **시뮬 환경으로 풀렸다**는 선례. 4B 활성급 모델이 딥리서치 평균 1위라는 점은 [[Qwen4-35B-A3B]]급 소형 MoE + 자체 환경 RL 조합의 가능성 제시.
- **대체 관계**: 라이브 웹 RL(비용·지연 병목)을 시뮬 로컬 검색으로 대체 — [[USDCraft]] v2의 "시뮬→실물 −15pp" 실전이 든 관측과 대비되는 **"sim-to-real 격차 없음" 주장**(검증은 볼트 몫).
- **허와 실**: 실 — 표 1 수치 · 233배/260배 절감 · 코드 공개. 허 후보 — "on par"(0.9 낮음) · "9/10"(1칸 패배).
- **액션**: dr-tulu2 레포에서 **DR-Anything 환경 합성 프롬프트·검증기 구조** 확인 — 자체 에이전트 RL 환경 설계 참고(설치 아님).

## 관련 페이지
- [[Allen Institute for AI (AI2)]] — 제작 조직(Tulu 계열 후속)
- [[Qwen]] — 기반 모델 Qwen3.5-4B
- [[하네스형-에이전틱-RL]] — 에이전트 RL 훈련 축
- [[에이전트-웹접근]] — 웹 검색 에이전트 능력 평가 축
- [[USDCraft]] — sim-to-real 격차의 반대 사례(로보틱스)
- [[자기제한-명시]] — 초록 표현 판정 대기
- [[ai-news]]

## 원본
- 출처: https://huggingface.co/papers/2612.02821
- 검증: 볼트 arXiv XML 실측 2026-12-07 — **제목·게재일 일치**("DR Tulu 2: Scaling Simulated Environments for Deep Research Agents" · 12-01 · 12 저자) · 본문 표 1 수치는 수집기 HTML 판독 인용
- 신뢰도: ⭐⭐ (본문 직접 판독 미실시 · 표 1은 저자 자체 재평가 설정 · 코드 ★80 = 관심 낮음)

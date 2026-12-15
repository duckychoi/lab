---
title: "harness2 — 모델 고정, 하니스만 재귀 최적화(Google Research Harness²)"
type: source
domain: ai-news
tags: [ai-news, github-trending, agent-harness, recursive-optimization, google-research, arxiv]
created: 2026-12-15
updated: 2026-12-15
sources: [https://github.com/google-research/harness2, arXiv:2610.14224]
reliability: high
---

**모델/레포**: google-research/harness2 · ★**28,898**(당일 +310 — 볼트 GitHub API 28,900 재확인 +2 드리프트) · Python · Apache-2.0 · 생성 2026-10-06 · 레포 설명란 공란(12-12 수집기 후보 이행) · arXiv 2610.14224 (Xu, Ruiyao 외 9인 — Google) · README 전문 열람(9,374B) · "not an officially supported Google product" 자인

## 핵심 인사이트
> [!insight] "하니스 8구성요소를 편집 단위로 보고, 그 편집을 과제 간에 재방문한다"
> 모델 가중치는 고정. 편집 가능한 8구성요소 — **시스템 프롬프트 · 가드레일 · 메모리 · 도구 안내 · 서브에이전트 · 스킬 · 스크립트 · 플러그인** — 을 재귀적으로 최적화. 2단 재귀: **① 과제 수준** = Propose–Probe–Compose(편집 제안 → 같은 과제에 시험 실행 → 실행 간 행동 차이로 합성 — **정답 피드백 없이** 대비로 학습) · **② 하니싱 수준** = 채택된 하니스 + 근거 있는 교훈을 누적 개선 하니스에 반영해 다음 과제에 재사용. 볼트 [[Self-Evolving-Agent-Harness]](하니스 자기진화 문헌 100건 분석 — "좋아졌다 58.2% vs 원인 규명 10.2%")가 지적한 **"무엇 때문에" 결핍**에 대한 구조적 응답: 대비(probe)와 교훈 누적(evidence-supported lessons)을 명시적으로 분리.

> [!note] 수치·구성 (README 열람)
> WorkBuddy-Bench +11.5점 · JobBench +4.5점 · LAB(법률) 부분통과율 +11.8%p — GLM-5 · Gemini 3.5 Flash, 1스텝, 3벤치×4 모델-하니스 구성. `--k` 재귀 예산(parallel=탐색 확장 / sequential=정제 심화). OpenCode·Codex 실행기. **로컬 데모는 무인증 실행 가능**(`harness2-demo --k 2` — 결정적 편집기 + 실제 Python 실행). 본 벤치는 Vertex AI 비용 발생.

> [!warning] 평가 무결성 자인
> "Executor network access is unrestricted, and Codex runs with its sandbox disabled. **Public benchmark rubrics may be accessible online.**" — 평가 전 네트워크 제한 설정 책임을 사용자에게 넘긴다. 공개 루브릭 접근 가능성을 README가 스스로 경고하는 점은 [[자기제한-명시]] 분모형이지만, 동시에 벤치 수치의 오염 가능성을 구조적으로 열어둔 것.

## 도메인별 추출
- **신뢰도**: ★28,900 · Google Research · arXiv 동봉 · README+수치 전부 열람. 벤치 수치는 자사 주장(독립 재현 없음).
- **즉시 활용**: YES(부분) — 무인증 로컬 데모는 바로 실행 가능. 모델 기반 벤치 재현은 Vertex 비용.
- **6개월 영향**: 하니스 편집을 "학습"으로 다루는 프레임이 표준화되면 프롬프트·스킬 튜닝이 수작업에서 대비 기반 자동화로 이동. 볼트 [[Harness-Handbook]] · [[HarnessDev]] 계열과 같은 축.
- **대체 관계**: 수작업 시스템 프롬프트 튜닝 · 스킬 설계 반복을 부분 대체.
- **허와 실**: +11.5p는 "1스텝" 기준이고 재귀 예산 늘리면 더 오른다는 주장 — k별 곡선은 README에 미공개.
- **액션**: `harness2-demo` 무인증 실행 → Propose–Probe–Compose가 실제로 어떤 편집을 만드는지 관찰.

## 관련 페이지
- [[Self-Evolving-Agent-Harness]] — "원인 규명 10.2%" 진단의 구조적 응답
- [[Harness-Handbook]] · [[HarnessDev]] · [[SkillOpt]] — 하니스 최적화 선행 소스
- [[하니스-자기최적화]] — 신설 개념
- [[에이전트-스킬]] · [[AI-에이전트-프레임워크]] — 8구성요소 분류와 대응

## 원본
- 출처: https://github.com/google-research/harness2 · arXiv 2610.14224
- 신뢰도: ⭐⭐⭐ (★28,900 · Google Research · arXiv · README 전문 열람 — 벤치 수치는 자사 주장)

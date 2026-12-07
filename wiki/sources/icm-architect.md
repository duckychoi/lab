---
title: icm-architect — 업무·아이디어를 "폴더 구조 = 에이전트 아키텍처"(ICM) 작업공간으로 설계·재구성하는 Agent Skill
type: source
domain: ai-news
tags: [ai-news, agent-skills, workflow, icm, folder-structure, claude-code, no-bench]
created: 2026-12-07
updated: 2026-12-07
sources: [https://github.com/RinDig/icm-architect]
reliability: medium
---

# icm-architect — ★7,749

**URL**: https://github.com/RinDig/icm-architect
**지표**: ★7,749(12-07 볼트 API 실측 · 수집기 12-07 7,743 — 대차 없음) · 오늘 Trending 종합 +2,723 · MIT · 생성 2026-07-18 · 마지막 push 10-24

## 핵심 인사이트
> [!insight] **오케스트레이션 코드를 폴더 구조로 대체 — "상태를 파일에 두면 기억 없는 에이전트도 이어서 일할 수 있다"**
> ICM(번호 매긴 폴더=순서 · 계층=컨텍스트 범위 · 마크다운 파일=상태) 방법론(arXiv 2603.16021)을 SKILL.md로 패키징. 두 모드: **Build**(설명에서 단계·검사·고정/가변 요소를 뽑아 최소 작업공간 생성) · **Restructure**(기존 폴더·레포·볼트를 catalog/contract/factory/product/dead로 분류 → 참조 관계 조사 → 이전 계획 승인 후 이동·검증). 판정 기준이 명시적이다 — **"기억 없는 에이전트가 파일만 보고 상태 파악 가능한가"(walk test)**. 코드가 아니라 파일 시스템이 오케스트레이션 상태를 소유하면, 에이전트 교체·세션 재시작에도 상태가 살아남는다. 모든 단계 끝에 사람·스크립트·소형 모델 3중 검사, 링크·인용 검사용 표준 라이브러리 Python 스크립트 동봉.
> 🎯 **이 볼트가 그 대상이다** — raw.md 대기열 → wiki/ 페이지 → index → log 파이프라인은 이미 "폴더 구조=상태"에 가까운 ICM 후보. Restructure 모드로 볼트 자체를 감사해 보는 것이 이 소스의 직접 적용.

> [!warning] 급상승은 확산이지 신규 릴리스가 아니다
> 코드 push가 **10-24 이후 44일간 없음** — 오늘 +2,723은 Trending 확산에 의한 것. 벤치 수치 0건. [[계수기-배수]] 관점: ★7.7k는 "주목"이지 "작동 검증"이 아니다. 방법론 근거(arXiv 2603.16021)는 명시돼 있으나 방법론 자체의 효과 측정은 논문 의존.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★7,749(볼트 실측) · MIT · 방법론 논문 명시(arXiv 2603.16021) · 벤치 0건 — "주장 없음+근거 없음"이라기보다 **방법론 선언 + 절차 검증 도구 동봉** 형태. walk test는 자체 정의 검사이지 외부 검증이 아님.
- **즉시 활용**: YES — 볼트 Restructure 감사. 볼트의 wiki/ 2,000+ 페이지를 catalog(소스)/contract(스키마 CLAUDE.md)/factory(수집기)/product(wiki·canvas)/dead(구식 페이지)로 분류하고 참조 관계(wikilink)를 조사하는 절차가 그대로 적용된다. 단 "이전 계획 승인 후 이동"이라 파일 이동은 반자동 — 볼트는 git 미사용이라 실수 복구가 어렵다는 점에서 이동 전 백업 필수.
- **6개월 영향력**: "에이전트 오케스트레이션 = 코드"라는 기본값에 대한 반례가 누적되는 중. 폴더 구조가 상태 소유자가 되면 Claude Code의 `~/.claude/skills/` 같은 진입 파일만으로 작업공간이 자기 서술적(self-describing)이 된다.
- **대체 관계**: [[에이전트-메모리-레이어]]의 최소 형태 경쟁 — agent-beacon류는 세션 이력을 지식으로 승격하는 "추가 계층"이고, ICM은 애초에 작업공간을 기억 가능한 구조로 만드는 "구조 축". 둘은 상충하지 않고 ICM이 전제, 메모리 레이어가 증강.
- **허와 실**: 실 — 절차 검증(3중 검사 · walk test · 링크 검사 스크립트)이 구체적으로 동봉됨. 허 후보 — ICM이 다른 오케스트레이션보다 낫다는 비교 측정 0건.
- **액션**: 볼트 Restructure 감사는 유익하나 지금은 원본 소스 수록이 우선 — 다음 배치 actionable 등재 후보.

## 관련 페이지
- [[에이전트-스킬]] — SKILL.md 패키징 계열
- [[에이전트-메모리-레이어]] — 파일=상태는 메모리 계층의 최소 형태
- [[LLM-Wiki]] — 볼트 자체가 ICM 적용 대상
- [[Claude-Code-워크플로우]] — `~/.claude/skills/` 진입
- [[계수기-배수]] — 무갱신 급상승 관측

## 원본
- 출처: https://github.com/RinDig/icm-architect
- 검증: 볼트 GitHub API 실측 2026-12-07 — ★7,749(수집기 7,743 대비 +6, 대차 없음) · MIT · push 2026-10-24
- 신뢰도: ⭐⭐ (★7.7k · 방법론 논문 명시 · 벤치 0건 · 44일 무갱신 상태에서의 급상승)

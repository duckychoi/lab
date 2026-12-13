---
title: "TokenEconomizer — 에이전트의 모델·가중치·코드는 그대로 두고, 세션이 쌓은 '저장소 경험'으로 비용을 줄인다"
type: source
domain: ai-news
tags: [ai-news, github-trending, claude-code, cost, plugin, agent-memory, harness, 에이전트-메모리-레이어, 하네스-설계-축, 자기제한-명시]
created: 2026-12-13
updated: 2026-12-13
sources: []
reliability: medium
---

# microsoft/TokenEconomizer — 경험 기반 블랙박스 코딩 에이전트 비용 제어

**URL**: https://github.com/microsoft/TokenEconomizer
**지표(2026-12-13 볼트 GitHub API 실측)**: ★ **8,999**(수집기와 **완전 일치**) · fork **648**(일치) · **MIT**(일치) · Python · 생성 **2026-10-13** · push **2026-12-01**(**12일 정지**) · open issues 52 · 당일 **+109**

> [!insight] 핵심 인사이트 — **세 가지 낭비를 "에이전트가 이미 읽는 경로"로만 줄인다**
> 코딩 에이전트의 반복 비용 3축 — ① 같은 저장소 사실의 **재학습**(선행 빌드 단계 · 동작하는 명령 표기), ② 한 번도 안 쓰인 **도구 정의의 재전송**, ③ 같은 실패를 도는 **루프** — 을 플러그인이 준다. 핵심 설계 제약은 *"모델 · 가중치 · 에이전트 코드 무변경"*: 사실은 **세션 시작 시 컨텍스트 주입**, 도구 제거는 **에이전트 자체 설정 경로**, 루프 개입은 **리다이렉트 메모 1회**(턴 중단은 안 함). 4원칙 중 두 개가 측정·안전의 정직성을 규정한다: **비용은 캐시 요금으로 계산하며 플러그인 자체 모델 호출비를 포함**, **모든 개입은 되돌릴 수 있다**(모순되는 후속 세션이 나오면 사실 폐기 · 제거 도구 복구 가능 · 진행 중 턴은 건드리지 않음).
> 🎯 **"3개 세션에서 반복 확인된 사실만 주입" 게이트**는 [[BCIT]] 의 Reject/Validate 선검증과 같은 계열 — **재사용 전에 증거를 요구하는** 구조.

## 수치 — 조합별 5행(teaser 이미지 alt 텍스트에서 문자로 확보)

| 조합 | 평균 비용 | Pass@1 |
|---|---:|---:|
| Claude Code + Sonnet 5 | **−23.6%** | **+1.3** |
| Claude Code + Opus 4.8 | **−30.9%** | **−1.0** 🔴 |
| Codex + GPT-5.6 Terra | −24.7% | +0.9 |
| Codex + GPT-5.6 Sol | −26.1% | +1.6 |
| Copilot CLI + Sonnet 5 | **−18.4%** | **+2.6** |

> [!warning] 🟡 이 표를 읽을 때의 주의 3건 (전부 보존)
> ① **전부 저자 측정**(UC Berkeley · Microsoft) — 독립 재현 미확인. 대신 README가 *"experiments/ 로 SWE-Bench · Web-Bench 재실행 가능"* + 프로젝트 페이지(tokeneconomizer.github.io)에 **per-repository 수치 · 주석 달린 9개 실행 로그**를 공개한다 — 재현 경로가 문자로 존재. ② **Pass@1 5조합 중 4개 상승**의 예외가 Opus 4.8(−1.0) — **비용 절감과 과제 성공이 무상관이 아님**을 저자 스스로 데이터에 남긴다([[인용-부호]] 층에서 상향 조합만 인용하면 왜곡). ③ 수치 행은 README 본문 + 이미지 alt 텍스트 양쪽에 있어 **이미지 봉인이 아니다**([[벤치마크-이미지-봉인]] 아님) — 단 Web-Bench 16–21% · 보안 감사 2종 6–20%의 세부는 볼트 미판독.

## 지원 범위 — 하네스 패치 버전에 묶여 있다

- **공식 4**: Claude Code(2.1.300–2.1.329) · Codex(0.153.1–0.171.0) · GitHub Copilot CLI(1.0.83–1.0.114) · **Pi**(1.2.0–1.5.2) — 수집기 요약("Claude Code · Codex · Copilot CLI · Pi")은 공식 4와 일치.
- **실험적 6**(볼트가 README Supported versions에서 추가 확인): opencode · Cursor Agent · **Grok Build** · **Hermes Agent(0.22.5)** · Antigravity CLI · Factory Droid.
- 🏆 **Hermes Agent 실험 지원** — micro-skills(사실 주입)와 리다이렉트는 검증됐으나 **도구 가지치기 불가**, Ink TUI · Desktop · 메신저 · cron · 서브에이전트 표면은 무시된다고 README가 명시 → [[에이전트-메모리-레이어]] 관점에서 "대화 기억"이 아니라 **작업 환경 기억**을 다루는 계열이 이 하네스에까지 도달. ⬜ 볼트 미검증.
- 🔴 **pushed 2026-12-01 = 12일 정지** + 지원이 하네스 **패치 버전 구간**에 정확히 묶임("이전 버전 not supported") — **하네스 업데이트 속도가 플러그인 생존 조건**이 되는 의존 구조. 수집기도 이 정지를 명시했다.

## 도메인별 추출 (ai-news · 교차 local-llm)

- **즉시 활용**: **YES** — 같은 저장소를 반복 작업하는 Claude Code/Codex/Copilot CLI/Pi 사용자, 설치 3줄(marketplace add → plugin install)·API 키 불필요·자격증명 비취급.
- **6개월 영향력**: "하네스를 고치지 않는 비용 제어"는 [[하네스-설계-축]] 의 새 외곽 축이다 — [[Freehand]] 가 하네스 자체를 비교했다면 이건 **하네스 밖에서 하네스의 비용을 줄이는** 층. 세션 로그 → 학습 → 재주입 루프는 스킬([[에이전트-스킬]])과 메모리([[에이전트-메모리-레이어]])의 경계에 있는 하이브리드.
- **대체 관계**: 수동으로 쌓는 CLAUDE.md/컨텍스트 파일 관리를 **측정 기반으로 자동화**. 프롬프트 캐시 요금 구조를 아는 측정(대부분 토큰이 캐시 재독)이 낭비 추정의 정확도를 만든다.
- **허와 실**: 실 = 30/30 저장소×조합 전칸 감소 + 되돌림 안전장치 + 재현 경로 공개. 허 = "비용 X% 절감"은 기본값 대비이고 절감 폭이 큰 저장소일수록 낭비가 컸던 저장소라는 선택 편향 가능성 ⬜ 미검증.
- **액션**: 설치 스모크(마이크로 스킬 1건 주입 → 다음 세션에서 재등장 확인) — 본체 actionable 등록 대상.

## 관련 페이지
- [[에이전트-메모리-레이어]] — 세션 간 저장소 사실 계승 = 작업 환경 기억(6분류의 대상이 대화 기억이었다면 이건 환경 층)
- [[하네스-설계-축]] · [[Freehand]] — 하네스 비교 vs 하네스 밖 비용 제어
- [[BCIT]] — 재사용 전 검증 게이트 계열 · [[에이전트-스킬]] — 스킬 층과의 경계
- [[hermes-agent]] — 실험 지원 대상 · [[agent-lightning]] · [[SkillOpt]] — Microsoft 에이전트 인프라 계열
- [[Microsoft]] — 운영 조직
- 같은 배치: [[sf-skills]] · [[khazix-skills]] · [[ollama]] — 에이전트 도구 층의 비용·스킬·런타임 3면

## 원본
- 출처: https://github.com/microsoft/TokenEconomizer
- 검증: **GitHub API 실호출(2026-12-13 볼트)** — ★8,999(**완전 일치**) · fork 648(일치) · MIT ✓ · Python ✓ · 생성 2026-10-13 · push 2026-12-01 · open issues 52 — **대차 0건**
- 확인 범위: README **32,828B** — 수집기가 앞 6.5천 자 + 수치 행 판독, **볼트는 섹션 헤더 26개 전수 + 6.5k 이후 주요 구간**(Results · How it works · Quick start · Supported versions · Everyday commands) 직독 + teaser 이미지 alt 텍스트(조합별 수치·3낭비 정의) 확보. 🔴 experiments/ · 프로젝트 페이지 · plugin/ 세부 limits 미열람 · 🔴 미실행
- 신뢰도: ⭐⭐ **medium** — 메타 완전 일치 · 수치 구조의 정직성(캐시 요금·자체 호출비 포함·역행 조합 보존)은 높으나 **전부 저자 측정**이고 12일 push 정지

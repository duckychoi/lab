---
title: "khazix-skills — 개인 블로거의 일상 스킬 7종. 그중 연구 스킬이 볼트의 출처-유형 판정 체계를 독립 재발명했다"
type: source
domain: ai-news
tags: [ai-news, github-trending, agent-skills, multi-agent, harness-design, 자기제한-명시, 하네스-설계-축, 요약자와-판정자-분리]
created: 2026-12-13
updated: 2026-12-13
sources: []
reliability: medium
---

# KKKKhazix/khazix-skills — Agent Skills 표준 스킬 7종 묶음

**URL**: https://github.com/KKKKhazix/khazix-skills
**지표(2026-12-13 볼트 GitHub API 실측)**: ★ **23,684**(수집기 23,683 대비 **+1 드리프트**) · fork **2,516**(수집기 2,517 대비 −1) · **MIT** · Python · created **2026-04-06**(약 8개월) · pushed 2026-12-09 · open issues **12**(이슈밀도 **0.05%** — 오늘 GitHub 6건 중 최저) · 오늘 **+320**

> [!insight] 핵심 인사이트 — **hv-analysis 의 출처 표기 규칙이 볼트 판정 체계의 독립 재발명 2번째 사례다**
> 연구 스킬 hv-analysis(횡종분석법)의 README 규정: *"每个关键事实后面都挂编号，文末一一列出出处，并标清是一手资料、二手转述还是当事方自述"* — **모든 핵심 사실에 출처 번호를 달고, 1차 자료 / 2차 전달 / 당사자 자기서술을 구분 표기**하며, 단일 출처·출처 불명·상충 지점은 정직하게 표시한다. 이것은 볼트의 `[[자기제한-명시]]`·`[[비매칭-비교]]` 판정 축과 **구조적으로 동일**하다. 10-16 [[Self-Evolving-Agent-Harness]] 의 `claim-audit-rubric` 5기호 체계가 첫 독립 재발명이었고, 이번엔 **개인 블로거의 일상 워크플로우 스킬**에서 같은 체계가 나왔다 — 판정 체계가 연구 전유물이 아니라 **"AI에게 조사를 맡기는 사람"의 필수 장비**로 수렴하고 있다는 신호.

## 7개 스킬 — 구성과 볼트 좌표

| 스킬 | 기능 | 볼트 좌표 |
|---|---|---|
| **agent-cast** | 사용 중인 코딩 에이전트가 로컬 설치된 다른 CLI 에이전트를 호출 — 독립 방안 작성·리뷰·별도 디렉터리 구현·변경 검토 | 🎯 **15종 자동 인식 목록에 [[hermes-agent]] 직접 포함**(아래) |
| **leader** | 모호한 요구를 `/goal`용 목표 명세서로 변환 — **목표 7문**(목적·완료 상태·증거·반부정행위·경계·우선순위·미지) + 제0문 *"이 해도는 네가 직접 잰 것인가"* | 🏆 **[[하네스-설계-축]] 의 사용자 측 반쪽** — "Goal 은 방향이고 Harness 는 금지 경로다. Harness 없는 Goal 에 AI 는 상상 못한 지름길을 항상 찾는다"(케네디 달착륙 선언의 *"안전 귀환"* = 단편 해법 삭제 예시) |
| **storage-analyzer** | 전체 디스크 스캔 → 3색(🟢🟡🔴) 등급 HTML 리포트 — 🟢 캐시는 에이전트가 삭제, 🟡 사용자 데이터는 휴지통까지만, 🔴 시스템은 열람만 | 권한 3단계 잠금 설계 — CleanMyMac 대비 *"무엇이고 지우면 무엇이 깨지는가"* 설명 동봉 |
| **aihot** | aihot.news AI 뉴스 조회 — **공식 배포 파일의 바이트 동일 미러**, 능력은 서버 측 `/api/v1/agent` 가 규정(스킬은 얇게 유지) | 서버 진화·스킬 고정 — 스킬을 **프로토콜 클라이언트**로만 쓰는 설계 |
| **neat-freak** | 작업 종료 후 `/neat` — CLAUDE.md/AGENTS.md · docs/ · **에이전트 메모리** 3층을 코드 현실과 정렬 + 규칙 이행 감사 | [[에이전트-메모리-레이어]] 의 **정비(management) 층** — "문서와 메모리가 뇌절(brain rot)했다"는 진단. 볼트의 lint 운영과 동형 작업 |
| **hv-analysis** | 종(시간축)×횡(동시기 경쟁) 교차 리서치 → 1~3만 자 PDF/Markdown, **번호 달린 출처 + 유형 표기**(위 인사이트) | 볼트 판정 체계 독립 재발명 2번째 |
| **khazix-writer** | 저자 개인 문체 스킬 — 금지어(赋能·抓手·闭环·"首先…其次") 명시, **4층 자기검증**, *"경험을 지어내지 않는다"* 자인 | 창작 스킬의 [[자기제한-명시]] — 스타일 자체에 부정 제약을 넣는 접근 |

## 🎯 agent-cast 의 15종 인식 목록 — 사실상 CLI 에이전트 생태계 인구조사

자동 인식: **Codex · Claude Code · Antigravity · 智谱 ZCode · OpenClaw** + **ACP 프로토콜 경유: Gemini CLI · Grok Build(구 Cursor) · OpenCode · Hermes Agent · pi · DeepSeek Harness · CodeBuddy · Qwen Code · Kimi Code · MiniMax Code**.
**볼트 보유 추정 5종이 그대로 등장**: [[hermes-agent]] · [[opencode]] · [[pi-agent-harness]] · [[openclaw]] · [[minimax-code]](명칭 일치 기준 — 동일성 별도 확인 안 함). 📌 **제3자 스킬이 "같이 돌릴 만한 에이전트"를 골라낸 목록**이 볼트가 트렌딩으로 모은 목록과 겹친다 — 인기 기준 수집과 실사용 조합 기준이 같은 지점을 가리킨다는 교차 증거. Python 3.9+ · 외부 의존 0 · 명령줄 로그인 전제(웹 전용 에이전트는 호출 불가).

> [!warning] README 가 스스로 밝힌 한계 — 2건 전부 보존
> ① **agent-cast 의 읽기 전용은 시스템 격리가 아니다** — *"提示约束加事后比对目录"* (프롬프트 제약 + 사후 디렉터리 비교)이며, **출처 불명 외부 코드·낯선 저장소 검토에 쓰지 말 것**을 README 가 직접 경고 → [[자기제한-명시]]. ② 15종 중 **macOS 실기 검증**이고 Windows/Linux 는 적응+3단계 테스트 수준. ③ 🔴 **벤치마크·효과 수치 0건** — 7개 스킬 전부 *"내가 매일 써서 유용했다"* 라는 저자 자기서술만 존재.

## 도메인별 추출 (ai-news)

- **즉시 활용**: YES — Claude Code 플러그인(`/plugin marketplace add KKKKhazix/khazix-skills`) 또는 폴더 복사로 바로 설치 가능. 실용 후보는 **leader**(목표 명세)·**agent-cast**(다중 모델 교차 검토)·**neat-freak**(세션 종료 정비). 단 효과는 자기서술뿐이므로 설치 후 자기 워크플로우로 스모크가 전제.
- **6개월 영향력**: "40+ 에이전트 호환"(Agent Skills 표준, agentskills.io) 배지 — 스킬 생태계가 하네스 비종속으로 굳어 가는 흐름의 소비자 측 표본([[anthropics-skills]] 표준 원본과 대조).
- **대체 관계**: storage-analyzer는 CleanMyMac류를, aihot은 뉴스 리더를 "스킬+서버"로 대체 시도. neat-freak는 세션 종료 루틴이 없던 공백을 채움.
- **허와 실**: ★23,684의 실은 **저자(数字生命卡兹克)의 위챗 공중호 영향력**이 상당 부분 기여했을 가능성 — 볼트는 팔로워 규모 미확인(⬜). 실은 스킬 7종이 전부 실행 가능한 Python+MD 파일 구조라는 것(CI로 3-OS 검증).
- **액션**: leader 스킬의 "목표 7문" 템플릿을 볼트 크론 지시문 작성에 이식해 볼 가치 — 이번 배치 중 [[TokenEconomizer]] 와 함께 에이전트 운영비 축 계열.

## 관련 페이지
- [[에이전트-스킬]] — 스킬 생태계 축 개념 · [[하네스-설계-축]] — leader 의 금지-경로 철학
- [[에이전트-메모리-레이어]] — neat-freak 의 3층 정렬 · [[자기제한-명시]] — 읽기 전용 한계 자인
- [[hermes-agent]] · [[opencode]] · [[pi-agent-harness]] · [[openclaw]] · [[minimax-code]] — agent-cast 인식 목록에 등장하는 볼트 보유 에이전트
- [[anthropics-skills]] · [[agentskills]] · [[wshobson-agents]] · [[mattpocock-skills]] · [[superpowers]] — 스킬 저장소 선례
- [[Self-Evolving-Agent-Harness]] — 독립 재발명 1번째 사례 · [[khazix-skills]]·[[Concat]]·[[PraisonAI]]·[[TokenEconomizer]]·[[ollama]] — 같은 배치

## 원본
- 출처: https://github.com/KKKKhazix/khazix-skills
- 검증: **GitHub API 실호출(2026-12-13 볼트)** — ★23,684(수집 23,683 **+1**) · fork 2,516(수집 2,517 **−1**) · MIT ✓ · Python ✓ · created 2026-04-06 · pushed 2026-12-09 · open issues 12 — **대차 0건(드리프트 ±1 이내)**
- 확인 범위: ✅ **README 전문 23,039B 열람(중국어)** — 🔴 **수집기가 앞 6천 자만 읽은 구간을 볼트가 전량 확보**(스킬 7개 상세 · agent-cast 15종 목록 · leader 7문 · CI 구성). 미열람: agent-cast/README.md · 각 SKILL.md 본문 · 🔴 미실행(설치 안 함)
- 신뢰도: ⭐⭐⭐ **medium** — 레포 메타·라이선스 완전 일치, README 구조적 주장(설치 경로·인식 목록)은 전문 대조됨 · **스킬 효과는 수치 0건 자기서술** · 저자 영향력(★ 상승 요인) 미분리

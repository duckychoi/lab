---
title: "sf-skills — 벤더가 자사 플랫폼의 '공식 스킬 저장소'를 운영하기 시작했다. 단, GA API와 같은 안정성 보장은 안 한다"
type: source
domain: ai-news
tags: [ai-news, github-trending, agent-skills, salesforce, vendor-skills, plugin, mcp, 에이전트-스킬, 자기제한-명시]
created: 2026-12-13
updated: 2026-12-13
sources: []
reliability: medium
---

# forcedotcom/sf-skills — Salesforce 공식 에이전트 스킬 · 플러그인 라이브러리

**URL**: https://github.com/forcedotcom/sf-skills
**지표(2026-12-13 볼트 GitHub API 실측)**: ★ **1,593**(수집기와 **완전 일치**) · fork **568**(일치) · **Apache-2.0**(일치) · Python · 생성 **2025-11-07** · push **2026-12-11** · open issues 108 · 당일 **+143**(Trending)

> [!insight] 핵심 인사이트 — **"스킬"이 벤더 배포 채널로 정착하는 사례가 또 늘었다. 이번에는 플랫폼 벤더다**
> Salesforce가 자사 개발 영역(Apex · Flow · SOQL · LWC · 커스텀 오브젝트 · 권한 세트 · Agentforce 에이전트)의 **공식 스킬 + builder 플러그인**(스킬에 에이전트 · 훅 · 명령 · **MCP 서버**를 묶은 매니페스트 단위)을 운영한다. 이전까지 볼트가 본 벤더 공식 스킬 저장소는 AI 회사([[anthropics-skills]] · [[openai-skills]])가 **자기 하네스용**을 배포하는 형태였는데, 이건 **SaaS 플랫폼 회사가 자사 개발 도메인 전체를 스킬로 포장**해 배포한다는 점이 다르다. 스킬이 "하네스의 확장"을 넘어 **"플랫폼 SDK의 대체 배포 형식"**으로 기능하는 첫 사례 좌표.
> 설치는 `npx skills add forcedotcom/sf-skills`(Agentforce Vibes에는 자동 설치) — 스킬 설치 경로의 표준화([[에이전트-스킬]])가 실제로 지켜지고 있다.

> [!warning] 🔴 벤더가 스스로 쓴 안정성 경계 — GA API와 스킬 층의 등급 차이
> README 38행(축자): *"**Expect frequent changes.** … Skills and plugins may be **renamed, restructured, or removed between releases** — they do not follow the same stability guarantees as GA platform APIs. … This repository is always the source of truth."*
> 📌 **벤더 스스로 "스킬 층은 제품 API보다 하위 안정성 등급"이라고 공표**한다 → [[자기제한-명시]] · 스킬을 파이프라인에 박아 쓰는 소비자에게는 **릴리스마다 깨질 수 있는 의존성**이라는 뜻. 같은 저장소의 자산인데 안정성 등급이 둘로 나뉜다는 공식 선언은 이번 배치 처음.

## 구성 — 수치는 없고 데모가 있다

- **스킬 기여 구조**: "Salesforce **and the broader community**" — 벤더 공식이지만 커뮤니티 혼합. ⬜ 벤더/커뮤니티 비율 미확인.
- **데모**: Claude Code · Codex CLI가 자연어 요청 → Lightning 앱 배포까지 가는 GIF/MP4(Salesforce Development **2.5.0** 기준, 35초/30초) — **하네스 비교 데모를 공식 배치**한 것 자체가 "스킬 소비자는 코딩 에이전트"라는 벤더의 전제를 보여준다.
- **버전 확인 경로**: plugin changelog(`plugins/builder/salesforce-development/CHANGELOG.md`)로 릴리스별 가용성 확인하도록 안내 — "소스 오브 트루스는 항상 이 레포"라는 선언과 짝.
- **수치 0건**: 성능 · 커버리지 · 속도 주장 전무. 벤치마크를 내지 않는 **유틸리티 배포형** 레포([[agentskills]] 계열과 같은 유형).

## 도메인별 추출 (ai-news)

- **즉시 활용**: Salesforce 개발을 코딩 에이전트로 하는 경우에만 YES. 그 밖에는 **"벤더 공식 스킬 저장소"라는 형태 자체**가 수집 가치다.
- **6개월 영향력**: 플랫폼 벤더들이 "우리 API 문서 대신 우리 스킬 저장소를 복사해 가라"로 옮겨오면, **스킬이 문서의 실행 가능한 형태**가 된다. 지금은 Salesforce 하나지만 패턴 관측 가치가 있다.
- **대체 관계**: 기존 Salesforce 문서·SDK를 대체하기보다 **위에 얹히는 계층**. [[anthropics-skills]]의 "표준은 agentskills.io, 레포는 배포 채널" 구조와 같은 방향.
- **허와 실**: ★1,593은 수집기 기준선(1,000) 직상 — 인기 신호로는 약하다. 실은 **공식성**(Apache-2.0 · 벤더 관리 · 문서 사이트 연결)이고 허는 "라이브러리가 크다"는 인상(스킬 개수·품질 목록 ⬜ 미집계).
- **액션**: star만. Salesforce 워크로드가 생기면 builder 플러그인부터 검토.

## 관련 페이지
- [[에이전트-스킬]] — 벤더 공식 저장소 축의 플랫폼 벤더 사례
- [[anthropics-skills]] · [[openai-skills]] · [[marketingskills]] · [[agentskills]] — 스킬 배포 채널 비교군
- [[자기제한-명시]] — "GA API와 다른 안정성 등급" 자기 공표
- [[Salesforce]] — 운영 조직(GitHub org forcedotcom)
- 같은 배치: [[khazix-skills]](개인 컬렉션) · [[TokenEconomizer]](하네스 플러그인) — 이번 배치는 스킬·플러그인 층이 세 방향(벤더 공식 · 개인 실전 · 하네스 비용)에서 동시에 도달했다

## 원본
- 출처: https://github.com/forcedotcom/sf-skills
- 검증: **GitHub API 실호출(2026-12-13 볼트)** — ★1,593(**수집기와 완전 일치**) · fork 568(일치) · Apache-2.0 ✓ · Python ✓ · 생성 2025-11-07 · push 2026-12-11 · open issues 108 — **대차 0건**
- 확인 범위: README **전체 7,846B 중 앞 1.8천 자 직독** + 안정성 경고(38행) · 클라이언트별 설치표 · changelog 안내 구간 검색 확인. 수집기 요약에 스킬 카탈로그 세부(스킬 개수 · 개별 스킬 목록)는 없었고 볼트도 미집계 · 🔴 미실행(설치는 Salesforce 계정·환경 필요)
- 신뢰도: ⭐⭐ **medium** — 레포 메타 완전 일치 · 벤더 공식 출처라 내용 왜곡 위험은 낮으나 **효과를 말하는 수치가 0건**이고 스킬 실 품질은 미검증

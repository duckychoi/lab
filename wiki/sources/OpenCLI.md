---
title: "OpenCLI — 웹사이트를 CLI 명령으로 바꾸고 로그인된 Chrome을 에이전트가 조작하게 하는 브라우저 자동화(사이트 어댑터 170+ · Claude Code/Cursor 스킬)"
type: source
domain: ai-news
tags: [ai-news, browser-automation, agent-web-access, chrome-session, site-adapters, claude-code-skills, playwright-alternative]
created: 2026-12-08
updated: 2026-12-08
sources: [https://github.com/jackwener/OpenCLI]
reliability: medium
---

# OpenCLI — ★32,472

**URL**: https://github.com/jackwener/OpenCLI
**지표**: ★32,472(12-08 볼트 GitHub API 실측 · 수집기 12-08 32,470 — +2 자연증가, 대차 없음) · 오늘 +124(Trending 종합) · Apache-2.0 · 생성 2026-03-14 · 마지막 push 2026-12-08

## 핵심 인사이트
> [!insight] **"[[에이전트-웹접근]]의 세 번째 길 — 헤드리스 브라우저도, 쿠키 내보내기도 아닌 '로그인된 실제 Chrome 공유'"**
> Chrome 확장(Browser Bridge) + 로컬 데몬으로 **사용자가 이미 로그인한 Chrome 세션**을 그대로 사용한다(쿠키 내보내기 불필요, 자체 LLM 호출 없음). 세 가지 용도: ① 내장 사이트 어댑터 170개 이상(Bilibili · Zhihu · Xiaohongshu · Reddit · HackerNews · Twitter/X 등) ② `opencli browser` 프리미티브(열기 · 클릭 · 입력 · 추출 · 스크린샷)를 **스킬로 Claude Code · Cursor에 제공**([[에이전트-스킬]]) ③ 새 어댑터 작성 · 테스트(`adapter init|check|test`). 출력은 기본 JSON(`{ok, data}` / `{ok:false, error}`), Node.js 20.18.1 이상, macOS · Windows용 트레이 앱(OpenCLIApp)도 있다.
> 구조적 의미: 인증 벽을 우회 기술이 아니라 **"사용자 세션 공유"로 푼 사례** — 기술 문제는 단순해지지만, 그 세션의 소유자(사용자)가 약관 리스크를 떠안는 구조가 된다.

> [!warning] 로그인 계정 자동 조작의 약관 · 계정 제재 위험은 사용자 책임 — README에 관련 안내를 확인하지 못했다
> "README에 안내가 없다"가 "안전하다"가 아님(미확인). 더해 README 상단에 **프록시 업체 스폰서 광고**가 있다 — 도구 권장 흐름과 후원의 분리를 의심해야 하고, **성능 수치 0건** — 어댑터 170+의 커버리지와 안정성은 README 주장으로만 존재한다. 실전 전제: **주계정 대신 별도 Chrome 프로필 사용**.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★32,472(볼트 실측) · Apache-2.0 · 2026-03 생성 9개월 만에 3.2만 스타 — 빠른 성장 축. 정량 벤치 0건, 어댑터 수(170+)는 README 주장.
- **즉시 활용**: **조건부 YES** — 로그인 필요한 사이트 수집을 에이전트에 맡길 때 Playwright MCP 대안. 조건은 ① 별도 Chrome 프로필 ② 공개 커뮤니티 사이트부터. 사내 계정 · 유료 구독 계정은 약관 확인 전 비권장.
- **6개월 영향력**: "에이전트가 내 로그인 세션을 쓰는" 패턴이 표준화되면 [[Claude-Code-워크플로우]]의 웹 단계가 API 키 없이 가능해진다. 반대로 사이트측 봇 탐지 · 약관 강화가 맞서는 갈등 축 — 양쪽이 동시에 성장하는 구조.
- **대체 관계**: Playwright MCP · 쿠키 내보내기 방식 자동화의 대체 후보 — 세팅 비용(쿠키 추출 · 세션 유지)을 없앤다. 사이트 어댑터 170+는 스크래퍼 유지보수 축과 겹친다.
- **허와 실**: 실 — 프리미티브(열기 · 클릭 · 입력 · 추출 · 스크린샷) · JSON 출력 계약 · 어댑터 작성 도구(`adapter init|check|test`)는 구현 명세가 구체적. 허 — 어댑터 커버리지 · 안정성 검증 수치 없음, 성능 수치 없음.
- **액션**: 별도 Chrome 프로필에서 공개 커뮤니티 어댑터(HackerNews 등) 1-2개 스모크. 스폰서 광고(프록시 업체)와 기능 권장의 관계 확인 후 실계정 도입 여부 결정.

## 관련 페이지
- [[에이전트-웹접근]] — 인증 벽을 "세션 공유"로 푸는 축
- [[에이전트-스킬]] — opencli browser 프리미티브를 Claude Code · Cursor 스킬로 제공
- [[Claude-Code-워크플로우]] — 스킬이 얹히는 대상 하네스
- [[Anthropic]] — Claude Code 스킬 생태계
- [[ai-news]] — 소속 도메인

## 원본
- 출처: https://github.com/jackwener/OpenCLI
- 검증: 볼트 GitHub API 실측 2026-12-08 — ★32,472(수집기 32,470, +2 자연증가 · 대차 0) · Apache-2.0 · 생성 2026-03-14 · push 2026-12-08 수집기 일치
- 신뢰도: ⭐⭐⭐ (★3.2만 · 활성 · 라이선스 확인 — 단 정량 벤치 0건 · 어댑터 170+는 README 주장 · 약관 안내 부재 미확인)
- 한계: README 판독(수집기 인용) 기반 — 본문 직접 판독 미실시. 어댑터별 품질 · 스폰서 광고 내용 · Playwright MCP 실측 비교 없음

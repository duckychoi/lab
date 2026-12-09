---
title: Vercel
type: entity
domain: ai-news
tags: [ai-news, company, frontend, agent-infra, agent-skill, registry]
created: 2026-09-11
updated: 2026-12-09
sources: [vercel-skills.md, vercel-ai.md]
reliability: high
---

# Vercel

> [!insight] 한 줄
> Next.js·프론트엔드 배포 플랫폼 기업. AI 축에서는 **[[vercel-skills]](⭐31,337·MIT)** 를 Vercel Labs 이름으로 운영하며 **에이전트 스킬의 패키지 매니저 층**을 가져갔다.

> [!insight] 포지셔닝 — 모델도 하네스도 아닌 **배급 층**
> 볼트가 추적한 에이전트 생태계 층위에서 Vercel의 자리는 명확하다:
> - 모델: [[Anthropic]]·[[OpenAI]]·[[DeepSeek]]·[[Moonshot AI]]
> - 하네스: [[Anthropic]](Claude Code)·[[PI-Desktop]]·[[qm]]
> - **배급/설치: Vercel** ← 여기
> → 🎯 **자기 에이전트를 만들지 않고 79개(자기보고) 에이전트 전부에 설치하는 도구를 만들었다.** 프론트엔드에서 쓰던 전략(프레임워크가 아니라 **배포**를 장악)과 같은 형태.
> → 2026-09-11 기준 `skills use`(설치 없이 프롬프트만 출력·파이프 가능)·`--agent '*'` 와일드카드까지 생기며 **레지스트리 → 패키지 매니저**로 이동했다.

> [!note] 볼트 추적 이력
> - **2026-04-23**: [[vercel-skills]] 최초 인제스트, ⭐15,695 — *"공식 레지스트리"* 로 기록
> - **2026-09-11**: ⭐**31,337**(2.0배), 성격이 **패키지 매니저**로 변화. 🔴 이 배치에서 raw가 **중복을 못 잡아** 신규 소스로 올린 건 → 볼트가 탐지해 갱신 처리
> - **2026-12-09**: [[vercel-ai]] — **AI SDK 본체**(vercel/ai · ★28,463 볼트 실측 · 2023-05 생성). 🎯 배급 층의 양단을 동시 보유하게 됨: "모델 호출 SDK"(vercel/ai · 제공자별 `@ai-sdk/*` 패키지)와 "스킬 레지스트리"([[vercel-skills]]). 기능 주장은 README 미판독으로 전부 미기재 · 라이선스 NOASSERTION(⚠️ 직접 확인 필요) · 2023년 레포라 신규 급상승 아님 — "★1,000 미보유" 선발 기준 유입([[기준선-재부상]] "도구형" 후보)

## 관련 페이지
- [[vercel-skills]]
- [[vercel-ai]]
- [[에이전트-스킬]]
- [[Anthropic]]
- [[OpenAI]]
- [[Google]]
- [[요약자와-판정자-분리]]

## 원본
- 출처: https://github.com/vercel-labs/skills (GitHub API 실호출 2026-09-11)
- 신뢰도: ⭐⭐⭐⭐ (기업 실체 명확 · 저장소 MIT · API 실측)

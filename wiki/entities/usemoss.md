---
title: usemoss — 검색 내장 저지연 추론 API moss의 운영 조직 (게이트웨이·모델 비공개 호스팅)
type: entity
domain: ai-news
tags: [ai-news, entity, github-org, rag, voice-agent, inference-api, polyform-shield]
created: 2026-12-12
updated: 2026-12-12
sources: [moss.md]
reliability: low
---

# usemoss

호스팅 LLM 추론 API **[[moss]]**(`moss/fastlane-1`)의 운영 조직(GitHub org). ★4,648 · 생성 2025-10-04 · push 2026-12-11.

> [!insight] 🎯 **"SDK만 오픈" 구조 — 오픈코어보다 한 단계 좁은 공개 범위**
> 이 조직의 공개물은 **클라이언트 SDK(Python · JS · Elixir · Swift · Go) · 예제 · 연동 코드뿐**이고, **게이트웨이와 모델은 비공개 호스팅**이다. README가 *"이 레포에는 클라이언트 · 예제 · 연동만 있고 게이트웨이와 모델은 없다"*고 **스스로 명시**한다([[선언된-구현체-공백]]). [[mem0ai]]·[[vectorize-io]]의 오픈코어(OSS 엔진 + 유료 클라우드)와 달리 **OSS 층 자체가 엔진이 아니다** — ★은 SDK 생태계의 인기이지 인프라의 공개를 뜻하지 않는다.
> 라이선스도 이중: **레포 전체 BSD-2-Clause · SDK·릴리스 바이너리는 PolyForm Shield** — 같은 저장소 안에 두 라이선스 공존. ⬜ 조직 정체(법인 · 국지 · 규모) 미확인.

> [!warning] 🟡 성능 주장의 근거 구조
> CALLM 벤치 1위(pass^5 64.5% · TTFT 242ms)는 **제3자 리더보드(Bluejay Labs)의 README 재게재값**이며 원문 대조 안 됨 · Tell-1 지연 비교는 스트리밍 조건이 달라 [[비매칭-비교]] 소지 — 게이트웨이·모델 미공개로 **제3자 재현 경로도 없다**. → [[RAG vs LLM-Wiki]] 제품화 축 좌표.

## 관련 페이지
- [[moss]] — 이 조직의 주요 레포(SDK · 예제 모음)
- [[선언된-구현체-공백]] · [[비매칭-비교]] — 공개 범위 · 벤치 조건 문제
- [[mem0ai]] · [[vectorize-io]] — 오픈코어 대조(에이전트 인프라 조직 좌표)
- [[Vercel]] — Vercel AI SDK 연동 예제 존재

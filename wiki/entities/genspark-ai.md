---
title: genspark-ai — AI 오피스 genoffice를 오픈소스로 내놓은 Genspark(GitHub org)
type: entity
domain: ai-news
tags: [ai-news, entity, genspark, office-documents, agent-skills, byok, 오픈소스]
created: 2026-12-12
updated: 2026-12-12
sources: [genoffice.md]
reliability: medium
---

# genspark-ai (Genspark)

[[genoffice]](★14,530 · Apache-2.0 · 2026-07-31 생성) 제작 조직. GitHub org `genspark-ai`.

> [!insight] **키 정책 — "Genspark 로그인"과 BYOK를 병행**
> genoffice의 AI 호출 키는 ① Genspark 로그인 또는 ② BYOK(Claude · OpenAI · Gemini · DeepSeek · Qwen 등 · **OpenAI 호환 로컬 서버 포함**)로 공급된다 — 자사 계정에 종속시키지 않고 **로컬 LLM 경로까지 열어둔** 배포 구조. 파일 I/O·변환은 로컬, AI 호출만 선택 제공자로 전송되므로, BYOK 로컬 경로를 택하면 문서 내용이 외부로 나가지 않는 구성이 이론상 가능하다. ⬜ 단 로컬 경로의 실제 동작(기능 제약 · 품질)은 미검증.

⬜ **미확인**: 법인 실체 · 본사 · 규모 · genoffice 외 조직 레포 전체 목록(README 부분 열람 범위에서 확인된 것은 이 레포뿐). Genspark라는 서비스 브랜드와 org의 관계도 레포 범위에서만 확인 — 독립 조사 미실시.

## 관련 페이지
- [[genoffice]] — 등재된 유일한 소스(12-12)
- [[Claude-Code-워크플로우]] — genoffice CLI/스킬의 소비자 축
- [[에이전트-스킬]] — 스킬 배포 형식
- [[ai-news]] — 소속 도메인

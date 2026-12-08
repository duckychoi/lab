---
title: "LangBot — Discord·Telegram·Slack 등 다중 메신저 봇을 하나의 코드베이스로 운영하는 셀프호스팅 플랫폼(Ollama·LM Studio 로컬 모델 백엔드 지원, 4년차 레포)"
type: source
domain: local-llm
tags: [local-llm, ai-news, messenger-bot, self-hosted, rag, mcp, ollama, lm-studio, plugin-architecture]
created: 2026-12-08
updated: 2026-12-08
sources: [https://github.com/langbot-app/LangBot]
reliability: medium
---

# LangBot — ★19,971

**URL**: https://github.com/langbot-app/LangBot
**지표**: ★19,971(12-08 볼트 GitHub API 실측 · 수집기 12-08 19,970 — +1 자연증가, 대차 없음) · 오늘 +338(Trending Python) · Apache-2.0 · 생성 2022-12-07 · 마지막 push 2026-12-08

## 핵심 인사이트
> [!insight] **"로컬 모델을 서빙하는 도구가 아니라, 로컬 모델이 닿아야 할 메신저 계층을 통째로 가져가는 플랫폼"**
> Discord · Telegram · Slack · LINE · QQ · WeChat/WeCom · Lark · DingTalk · KOOK · Matrix(브리지로 WhatsApp · Signal 등)에 **하나의 코드베이스로** 봇을 붙이는 서버. 다중 턴 대화 · 도구 호출 · 멀티모달 · 스트리밍, 내장 RAG, Dify · Coze · n8n · Langflow 연동, MCP 지원, 플러그인, 웹 관리 패널(YAML 편집 불필요), 접근 제어 · 속도 제한 · 금칙어 필터. 모델 백엔드는 OpenAI · Anthropic · Gemini · DeepSeek · **Ollama · LM Studio** 등 — 즉 [[local-llm]] 도메인의 로컬 모델을 클라우드 API와 같은 봇 파이프라인에 끼워 넣는 자리다. 설치는 원라인 스크립트(`lbctl`, 포트 5300) 또는 Docker Compose.
> 🏆 오늘 +338은 **2022-12 생성 4년차 레포의 재조명** — 신규 출시가 아니다([[계수기-배수]] GitHub형: 오래된 레포 트렌딩은 "존재 확인" 사건이지 "새 기능" 사건이 아님). 텔레그램 봇을 이미 운용하는 입장에서의 실용성은 한 줄로 요약된다 — **다중 메신저 확장용 비교 후보**.

> [!warning] 셀프호스팅 무료 제품의 README가 유료 LangBot Cloud를 "권장" 1순위로 안내
> 셀프호스팅이 무료라는 사실은 명시돼 있으나, 문서 흐름 자체가 유료 제품 우선 구조. 벤치 수치 0건 — 성능 주장이 아예 없으므로 비교 축은 "메신저 커버리지 + 설치 편의"뿐이다. 유료 안내가 기능 차이를 설명하는지(예: Cloud 전용 기능 유무)는 README 판독 범위에서 미확인.

> [!note] 워크플로 캔버스는 README가 **Beta**로 표기 — 도입 시 안정 기능(봇 · RAG · 플러그인 · 웹 패널)과 베타(캔버스)를 구분해서 써야 한다.

## 도메인별 추출 (local-llm)
- **실용성 판단**: **실배포 가능** — Docker Compose 또는 `lbctl`(포트 5300) 원라인. 하드웨어 부담은 모델 백엔드 몫이고 봇 서버 자체는 경량 — Ollama · LM Studio에 로컬 모델을 붙이면 봇 계층만 이 도구가 담당한다. 지연시간 등 성능 수치는 미제공(벤치 0건).
- **메모리 아키텍처**: 내장 RAG + 다중 턴 대화 상태를 플랫폼이 보관하는 **패키지형** 구성 — 외부 벡터 DB 설계 없이 시작 가능. 세부 스토어 구성(임베딩 모델 지정 방식 등)은 README 범위에서 미확인.
- **Hermes(ChinameBot) 적용**: **YES 후보** — 텔레그램 봇 운용 관점에서 가장 직접적인 후보. 같은 봇을 Slack · Discord로 확장해야 할 때 코드 재작성 없이 커버된다. 단 현재 단일 메신저 봇이 안정적이라면 교체 이득은 없고, 도입 전 Cloud 권장 문구 뒤의 셀프호스팅 기능 동등성 확인 필요.
- **트레이드오프**: 커버리지(메신저 10+) 대비 제어 세분화 — 접근 제어 · 속도 제한 · 금칙어 필터는 내장이지만 파이프라인 커스터마이징은 플러그인 구조를 따라야 한다. 도구 호출 · MCP 지원은 에이전트 도구 연결 축([[에이전트-스킬]])과 호환되는 자리.
- **오픈소스 구현체**: 당장 실행 가능 — https://github.com/langbot-app/LangBot (Apache-2.0). 같은 "다중 메신저 LLM 봇" 축 기존 소스 [[AstrBot]]과 직접 비교 후보.

## 관련 페이지
- [[계수기-배수]] — 4년차 레포 +338 트렌딩 판별(GitHub형)
- [[AstrBot]] — 같은 다중 메신저 통합 AI 챗봇 플랫폼 축의 직접 경쟁 소스
- [[OpenAI]] · [[Anthropic]] — 지원 클라우드 모델 공급자
- [[에이전트-스킬]] — 도구 호출 · MCP 지원이 닿는 에이전트 도구 연결 축
- [[local-llm]] — 소속 도메인(Ollama · LM Studio 로컬 백엔드)

## 원본
- 출처: https://github.com/langbot-app/LangBot
- 검증: 볼트 GitHub API 실측 2026-12-08 — ★19,971(수집기 19,970, +1 자연증가 · 대차 0) · Apache-2.0 · 생성 2022-12-07 · push 2026-12-08 수집기 일치
- 신뢰도: ⭐⭐⭐ (★2만 · 4년 활성 · 라이선스·생성일 확인 — 단 정량 벤치 0건 · README가 유료 Cloud 우선 안내)
- 한계: README 판독(수집기 인용) 기반 — 본문 직접 판독 미실시. 메신저별 기능 격차(예: Matrix 브리지의 제약)와 Cloud vs 셀프호스팅 기능 차이 미확인

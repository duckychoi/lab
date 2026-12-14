---
title: "helix-foundry — 회사 데이터(DB·SaaS·문서)를 연결해 에이전트가 온톨로지 초안을 작성하고 HelixDB 그래프로 적재, 모든 값을 원본 행·문서 인용으로 추적, Analyst는 번호 매긴 출처로 답한다 — Palantir Foundry 온톨로지의 오픈소스 대안 표방(Apache-2.0 · ★2,567 · 생성 2개월 신작)"
type: source
domain: ai-news
tags: [ai-news, knowledge-graph, ontology, provenance, helixdb, mcp, local-llm, rag-vs-wiki, palantir-alternative, data-integration]
created: 2026-12-14
updated: 2026-12-14
sources: [https://github.com/HelixDB/helix-foundry]
reliability: medium
---

# helix-foundry — HelixDB/helix-foundry

**URL**: https://github.com/HelixDB/helix-foundry
**지표**: ★**2,567**(볼트 GitHub API 실측 2026-12-14 · 수집기와 정확 일치 · 당일 +29) · Go · Apache-2.0 · 생성 2026-10-07(~2개월 신작) · push 2026-12-13 · Docker Compose 로컬(포트 3000·8333, Compose v2) / Helix Cloud 호스티드 병행 · 로컬 AI는 ANTHROPIC_API_KEY·OPENAI_API_KEY 또는 Ollama(`--profile ollama`)·LM Studio

## 핵심 인사이트
> [!insight] **"볼트 wiki가 하는 일 — 소스→엔티티→개념 온톨로지 + 출처 추적 — 을 회사 데이터에 대해 제품화한 것"**
> 🏆 이 페이지의 핵심. README 스스로 4역할 정의: (1) **"AI 에이전트의 회사 뇌"** — 회사가 탐험하는 그래프를 에이전트도 Helix MCP 또는 내장 **Analyst**로 동일하게 사용(각 도구를 따로 검색하지 않음) (2) **"Palantir Foundry 온톨로지의 오픈소스 대안"**(자기 표방, Apache-2.0) (3) 접근 제어 있는 셀프호스트 KG — RBAC·디렉터리 동기화는 Helix Cloud·자체 클라우드·온프레 기준이며 **"온톨로지의 팩트는 그 출처를 볼 수 있는 사람에게만 보인다"**(RBAC-출처 연동 규칙) (4) 내 데이터·내 모델 — 로컬 Ollama·LM Studio 지원. 핵심 원칙은 **"every value traced back to where it came from — a table row, or a quote in a document"**: 볼트의 출처 추적 원칙의 그대로의 제품화. 동작 흐름: 커넥터로 DB·SaaS·문서 연결(30여 종 — PostgreSQL·MySQL·SQL Server·Oracle·SAP HANA·MongoDB·Snowflake·BigQuery·Redshift·Databricks·ClickHouse·S3·Stripe·Salesforce·Jira·Notion·Google Workspace·Microsoft 365 등, 문서 Markdown·PDF, 표 CSV·TSV·JSON·Parquet) → 동기화는 PostgreSQL·MySQL CDC(가능한 경우)+나머지 증분 읽기 → **온톨로지 에이전트가 타입·링크·규칙·출처 테이블 초안 작성** → 사람이 리뷰·편집 후 버전을 current로 지정 → HelixDB 적재 → Analyst가 모든 주장에 번호 매긴 출처를 붙여 답변. README는 Claude Code·Codex·Cursor에 붙여 넣는 **에이전트 온보딩 프롬프트**까지 제공 — 비밀(API 키·DB 비밀번호)은 브라우저에서 입력하고 에이전트에게는 건네지 않는 설계, git·docker 명령은 하나씩 승인하라고 명시.

> [!warning] 2개월 신작 · RBAC는 클라우드판 기준 · "Palantir 대안"은 자기 표방
> 생성 2026-10-07로 약 2개월 — 기능·수치의 안정성은 README 단계이며 볼트 README 판독 시점에 성능 수치는 전무. RBAC·디렉터리 동기화는 README 명시상 **Helix Cloud·자체 클라우드·온프레 기준** — 로컬 Docker판(사인인 불필요한 "My workspace")의 접근 제어 범위는 README에 미서술. 커넥터 30여 종은 README 열거 기준이고 개별 커넥터의 성숙도는 미확인. "Palantir Foundry 온톨로지의 오픈소스 대안"은 자기 표방 — 기능 대등성을 검증하는 자료는 README에 없다.

## 도메인별 추출 (ai-news)
- **신뢰도**: ★2,567·당일 +29 — 수집기와 일치. 생성 2개월 신작에 이 속도는 신작 급상승 패턴. README 직접 판독 완료 · Apache-2.0 확인. 단 제품 나이가 짧아 재현·안정성의 근거는 아직 없음.
- **즉시 활용**: **볼트 목적(개인 wiki)에는 부적합** — 이건 "회사 데이터용" 도구. 그러나 볼트 [[LLM-Wiki]] 파이프라인(소스→엔티티→개념, 출처 추적)과 **구조가 동형**이라 파이프라인 개선 아이디어의 외부 참조로 즉시 가치. 특히 (1) 온톨로지 초안은 에이전트가, current 승격은 사람이 하는 버전 게이트 (2) RBAC를 출처 가시성에 연동한 규칙 (3) 비밀을 에이전트에게 안 보내는 온보딩 설계는 볼트 워크플로우에 바로 비교 대상이 되는 3점.
- **6개월 영향력**: "온톨로지 초안 = 에이전트, 승인 = 사람" 워크플로우가 에이전트-메모리·지식관리 축의 표준 패턴이 될 가능성. HelixDB(그래프 DB)와 Foundry(온톨로지 레이어)의 분리 + MCP로 에이전트에 노출하는 설계는 [[에이전트-메모리-레이어]] 논의에 직접 참조 가능. 2개월 만의 별 속도(+29/일)가 6개월 지속되는지가 성숙도 관전 포인트.
- **대체 관계**: RAG 대비 **그래프+온톨로지+출처추적** 축 — 볼트의 [[RAG vs LLM-Wiki]] 논의에 정확히 걸리는 실사례. Mem0류 메모리 계열과는 달리 기업 데이터 소스의 동기화·스키마화가 전면. Palantir Foundry의 오픈소스 대안 표방(자기 선언).
- **허와 실**: **실** — 커넥터 목록·CDC/증분·출처 추적·로컬 모델 경로가 구체적이고 Docker Compose 한 줄 재현(`docker compose up -d --wait`), 샘플 회사(Acme Corp — PostgreSQL 데이터+contracts·call notes·incident report 문서)를 제공해 공짜 체험 경로 존재. **허** — "회사 뇌" 슬로언, Palantir 대등성 자료 부재, RBAC 온프레 세부 미서술, 성능 수치 전무.
- **액션**: (1) [[LLM-Wiki]]·[[에이전트-메모리-레이어]] 축의 6개월 재관측 후보로 기록 (2) 볼트 파이프라인과의 구조 비교 노트는 추후 synthesis 때 검토 — 이번 생성은 소스 페이지만 (3) 로컬 모델(Ollama) 동작 품질은 관심 있으면 `--profile ollama`로 실험 가능.

## 관련 페이지
- [[HelixDB]] — 적재 대상 그래프 DB(제작 조직 동일)
- [[LLM-Wiki]] — 볼트 자체 구조와 동형(소스→엔티티→개념 온톨로지 + 출처 추적)
- [[에이전트-메모리-레이어]] — 온톨로지·에이전트 지식 축
- [[RAG vs LLM-Wiki]] — RAG 대비 그래프+출처추적 축이 걸리는 볼트 논쟁
- [[ollama]] — 로컬 모델 경로(`--profile ollama`)
- [[local-llm]] — 로컬 모델 소속 도메인
- [[ai-news]] — 소속 도메인

## 원본
- 출처: https://github.com/HelixDB/helix-foundry
- 검증: 볼트 GitHub API 실측 2026-12-14 — **★2,567 · Go · Apache-2.0 · 생성 2026-10-07 · push 2026-12-13**(수집기 값과 정확 일치 · 당일 +29) · 볼트 README 판독 2026-12-14 — 커넥터 목록·CDC/증분·출처 추적·RBAC 범위·에이전트 온보딩 프롬프트는 README 인용
- 신뢰도: ⭐⭐ (README 직접 판독 완료 · 2개월 신작 · 본문 기능 검증은 미실시 · ★2,567 · 당일 +29)
- 한계: 커넥터별 성숙도·성능 수치 부재 · RBAC의 로컬판 동작 범위 미서술 · Palantir Foundry와의 기능 대등성 검증 자료 없음 · HelixDB 그래프 DB 자체의 성능·안정성은 별도 평가 필요 · 문서(documents) 소스의 파싱 품질 미확인

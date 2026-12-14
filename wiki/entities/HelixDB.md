---
title: HelixDB
type: entity
domain: ai-news
tags: [entity, org, graph-db, ontology, knowledge-graph]
created: 2026-12-14
updated: 2026-12-14
sources: [helix-foundry.md]
reliability: medium
---

# HelixDB

GitHub 조직 `HelixDB` — 그래프 DB + [[helix-foundry]](★2,567 · 에이전트 온톨로지 파운드리) 제작. 볼트 최초 등재(12-14 배치).

## 관측

- 🏆 **"에이전트가 온톨로지 초안을 작성 → 그래프 적재 → 모든 값이 원본 행/인용으로 추적"** — 볼트 위키([[LLM-Wiki]])가 수작업으로 하는 일(소스→엔티티→개념 + 출처 추적)을 회사 데이터에 대해 제품화한 구조. 인용 역추적을 DB 제약으로 강제한다는 점이 핵심 차별.
- 오픈코어 구조 관측: Docker Compose 로컬 실행(Apache-2.0) + RBAC는 클라우드판 기준 — [[vectorize-io]]·[[mem0ai]] 선례의 오픈코어 3번째 관측.
- 로컬 모델 지원(Ollama·LM Studio) — 온톨로지 생성도 [[local-llm]]으로 가능.
- 레포 생성 2026-10-07 ~2개월차 신작 · Palantir Foundry 온톨로지의 오픈소스 대안 표방.

## 관련 페이지
- [[helix-foundry]] · [[에이전트-메모리-레이어]] · [[LLM-Wiki]] · [[local-llm]] · [[vectorize-io]](오픈코어 선례)

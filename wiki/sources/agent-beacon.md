---
title: agent-beacon — 20+ 코딩 에이전트 하네스의 세션 이력을 재사용 지식으로 바꾸는 메모리 레이어 (Go)
type: source
domain: local-llm
tags: [local-llm, agent-memory, observability, agent-security, siem, go, cloud-warning]
created: 2026-12-06
updated: 2026-12-06
sources: [https://github.com/Asymptote-Labs/agent-beacon]
reliability: medium
---

# agent-beacon — ★4,034

**URL**: https://github.com/Asymptote-Labs/agent-beacon
**지표**: ★4,034(12-06 볼트 API 실측 · 수집기 12-05 3,992 — 하루 +42 자연 증가) · Trending Go · MIT · Go · 생성 2026-05-12 · 최신 릴리스 v1.3.68(2026-11-28) · 토픽 memory · observability · agent-security · SIEM

## 핵심 인사이트
> [!insight] **세션 이력(감사 로그)과 메모리(재사용 지식)를 하나의 파이프라인으로 묶었다**
> Claude Code · Cursor · Codex · OpenCode · Cline 등 **20+ 하네스**의 세션(프롬프트 · 응답 · 도구 호출 · 명령 · 편집 · 승인 · MCP 활동 · 토큰)을 JSONL로 수집해 정확히 재생하고, 그중 유용한 작업 흐름 · 수정 · 디버깅 패턴을 **검토된 지식으로 승격**해 MCP/Agent Skills로 다음 에이전트가 조회하게 한다. [[에이전트-메모리-레이어]] 분류상 **"하네스 간 공유 외부 메모리"** 칸 — 메모리 소유 위치가 개별 하네스가 아니라 그 위의 별도 계층(cindy의 클라이언트 이동과 반대 방향). SIEM 토픽이 붙은 점이 상징적: 세션 전문을 감사 로그로 쓰는 회사용 기능과 에이전트 메모리가 같은 저장소에서 갈라져 나온다.

> [!warning] 설치 기본값이 Beacon Cloud다 — 로컬 전용은 명시적 opt-out
> ⚠️ **대화형 설치는 beacon.sh 로그인 후 Beacon Cloud가 기본 선택**(Local은 명시적 opt-out — README 원문 확인). 세션 전문에는 자격증명이 섞일 수 있으므로, 로컬 전용으로 쓰려면 **설치 단계에서 직접 골라야 한다**. brew · deb/rpm(체크섬 검증 설치 스크립트) · MDM · CI 설치 경로 제공. 지식 승격 품질에 대한 정량 평가는 없음.

## 도메인별 추출 (local-llm)
- **실용성 판단**: 로컬 실행 가능(Go 단일 바이너리 계열) — 단 위 경고대로 설치 시 로컬 선택 필수. 20+ 하네스 지원은 파서 생태계의 실질 자산.
- **메모리 아키텍처**: 수집(JSONL 전문 재생) → 패턴 추출 → **검토된 지식 승격**(사람 검토 게이트) → MCP/Skills 조회. KV/RAG가 아니라 "이력에서 규칙을 뽑아 지식 베이스로 승격" 방식 — [[에이전트-메모리-레이어]]의 지식-승격 축.
- **Hermes 적용**: 지금 바로 NO(클라우드 기본값 · 승격 파이프라인 검증 필요) — 로컬 전용 설치 시험 후 재판단.
- **트레이드오프**: 감사 로그 관점에서는 전문 수집이 장점, 프라이버시 관점에서는 비용. 승격 품질 미측정.
- **오픈소스 구현체**: MIT · Go · v1.3.68(11-28) — 당장 설치 가능.

## 관련 페이지
- [[에이전트-메모리-레이어]] — 분류 등재(하네스 간 공유 외부 메모리)
- [[weave-router]] — 에이전트 운영 계층(Go · 자체 호스팅) 인접
- [[OpenShell]] — 에이전트 보안 인프라 인접
- [[local-llm]]

## 원본
- 출처: https://github.com/Asymptote-Labs/agent-beacon
- 검증: GitHub API 실측 2026-12-06 — ★4,034(수집기 3,992 대비 +42, 자연 증가) · MIT · v1.3.68. 기능·경고 문구는 수집기 판독 + README 원문 확인(수집기 "Local은 명시적 opt-out" 표현 인용)
- 신뢰도: ⭐⭐ (★4k · 승격 품질 정량 평가 없음 · 클라우드 기본값 위험 자인)

---
title: "deja-vu — 코딩 에이전트 55종의 세션 로그를 그 자리에서 색인하는 로컬 메모리(LLM 호출 0)"
type: source
domain: local-llm
tags: [local-llm, agent-memory, session-logs, sqlite, fts5, go, coding-agents, claude-code]
created: 2026-12-16
updated: 2026-12-16
sources: [https://github.com/vshulcz/deja-vu]
reliability: medium
---

**레포**: vshulcz/deja-vu · ★**1,923**(볼트 GitHub API 재확인 · 당일 +44 · 12-14부터 3회째 후보 → **이행**) · Go · MIT · 생성 2026-07-14 · push 12-16 · 포크 270 · 오픈이슈 31

## 핵심 인사이트
> [!insight] 에이전트 기억의 새 서브타입 — "모델을 다시 부르지 않는 기억": 이미 디스크에 남은 세션 로그를 FTS5로 색인하는 것만으로 메모리를 만든다
> 코딩 에이전트 **55종**(Claude Code·Codex·Cursor·Gemini CLI 등)이 이미 남긴 세션 로그를 로컬에서 색인 — **LLM 호출 0 · API 비용 0**, Go 단일 바이너리(18.6MB), SQLite FTS5. 과거 이력 즉시 검색, /compact 후 결정사항 복구 패킷 주입, `deja handoff`(에이전트 간 목표·결정·미완 작업 이전), SSH 암호화 동기화, `deja restore/blame`(커밋 전 덮어쓴 코드 복구 · 라인별 작성 세션 추적). [[에이전트-메모리-레이어]]가 쌓아온 유형(대화 압축·벡터 저장·환경 계승·온톨로지 그래프)에 **"기존 로그의 후행 색인(零추론)"** 칸이 추가된다 — 기억의 비용을 추론 토큰에서 색인 유지로 바꾼 점이 신선하다.

> [!warning] 비교표는 자사 측정
> README 주장: 기존 이력 hit@5 **36/100**(claude-mem 0 · MemPalace 20), MCP 스키마 477토큰, 19,195세션 색인 13.6초. **전부 자사 벤치** — 평가 프로토콜·세션 분포 공개 여부 미확인. claude-mem 0은 세션 로그 색인이 아닌 다른 방식이라는 뜻일 수도(판독 필요). hit@5 36/100은 절반 실패 — "잡힌다"고 읽으면 안 된다.

## 도메인별 추출 (local-llm 템플릿)
- **실용성 판단**: 실배포 가능 — 단일 바이너리·LLM 호출 0이라 부작용 위험이 낮음. 19,195세션 13.6초 색인은 자사 수치.
- **메모리 아키텍처**: **후행 색인형** — 저장소는 SQLite FTS5(키워드). 벡터·임베딩 없음. 기억 생성이 사용 시점이 아니라 로그 발생 시점과 분리.
- **Hermes 적용**: 볼트 Claude Code 세션 로그(`~/.claude/projects/`) 대상 즉시 실험 가능 — **actionable 1순위**.
- **트레이드오프**: 비용 0·지연 낮음 ↔ 키워드 검색 한계(의미 검색 아님) · hit@5 36/100(자사 측정).
- **오픈소스 구현체**: 본체(MIT · Go).

## 관련 페이지
- [[에이전트-메모리-레이어]] — 갱신: "후행 색인형" 서브타입 신설
- [[claude-mem]] — 비교표에 등장한 기존 메모리 도구(15.x 업로드 사건 이력 보유)
- [[TokenEconomizer]] — "환경 계승"형(12-13)과 대조: 이쪽은 대화·세션 기록 계승
- [[hindsight]] · [[agent-beacon]] — 에이전트 메모리 축 기존 좌표
- [[serena]] — 같은 배치 코딩 에이전트 인프라(툴 계층 ↔ 메모리 계층)

## 원본
- 출처: https://github.com/vshulcz/deja-vu
- 신뢰도: ⭐⭐⭐ (GitHub API 실측 · MIT — 비교 수치는 자사 벤치로 한정 해석)

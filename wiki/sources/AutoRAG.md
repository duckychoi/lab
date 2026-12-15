---
title: "AutoRAG 2.0 — 로컬 우선 개인 사서 에이전트형 RAG(증거 장부 재검증)"
type: source
domain: ai-news
tags: [ai-news, github-trending, rag, local-first, mcp, korea, evidence-verification, hwp]
created: 2026-12-15
updated: 2026-12-15
sources: [https://github.com/Marker-Inc-Korea/AutoRAG]
reliability: high
---

**모델/레포**: Marker-Inc-Korea/AutoRAG · ★**7,016**(당일 +148 — 볼트 GitHub API 정확 일치) · TypeScript · Apache-2.0 · 생성 2024-01-10(연식형 — 원래 Python RAG AutoML) · README 전문 열람(16,625B) · 한국 조직(Marker-Inc-Korea · NomaDamas) · 데스크톱 앱 Dazzi 병행 배포

## 핵심 인사이트
> [!insight] RAG AutoML이 **"개인 사서"로 재탄생하며 검증 계층(EvidenceLedger)을 앞에 세웠다**
> 원래 AutoML 도구(Python, `legacy/`로 이전·유지보수 모드)를 전면 재작성. 핵심 구조: **① 2단계 검증 답변** — 빠른 첫 답변 스트리밍 후 `revise_answer`가 검색 청크와 대조해 주장을 제자리 재검증(**EvidenceLedger**) · **② 완전 로컬 검색** — EmbeddingGemma 2(768d) + SPLADE 스파스 + CDC 증분 청킹, 파일 내용은 명시적 설정 없이 원격 임베더 미전송 · **③ 모델 없이 쓰는 Lite 모드** + MCP 서버 + TS SDK(`@autorag/librarian`) — Claude Code·Codex·Cursor·Hermes에서 바로 구동. ⚠️ [[AutoRAG-증거-장부]] "답이 맞나"를 답변 후에 닫는 구조는 볼트 인제스트 판정 체계(주장-근거 분리 · [[인용-부호]])와 동형 — 제품화된 첫 RAG 쪽 표본. [[helix-foundry]]("팩트=원본 행 추적")와 같은 배치 계열: **출처 역추적이 특장점이 아니라 기본 계층이 되는 흐름**.

> [!note] 구성·한국 컨텍스트 (README 열람)
> Quick Look 프리뷰: Markdown · 코드 · PDF · 영상 · 오디오 · Office · **HWP/HWPX(로컬 렌더링)**. 중복 파일 탐지(`final/v3/(1)` 묶기 — dupey). Slack · 카카오톡 · 메일 · 코딩 에이전트 세션까지 검색 범위. 최소 요구: ≥8GB RAM. macOS · Linux · Windows.

## 도메인별 추출
- **신뢰도**: ★7,016 · Apache-2.0 · README 열람. 검색 품질 벤치 수치는 README에 미공개(구 버전 AutoML의 평가 프레임워크 유산은 legacy에).
- **즉시 활용**: YES — `bun install -g @autorag/librarian` → MCP 서버로 Claude Code 연동. HWP 미리보기는 국내 문서 워크플로우에 직접 해당.
- **6개월 영향**: "로컬 파일 + 에이전트 + 근거 재검증"이 개인 지식 관리의 기본형이 되는지 — [[LLM-Wiki]](볼트 파이프라인)와 구조 대조 가능한 표본.
- **대체 관계**: 클라우드 RAG(SaaS 노트 검색)의 로컬 대안. 기존 AutoRAG 1.x(파이프라인 최적화)는 유지보수 모드로 사실상 대체.
- **허와 실**: "사서" 은유는 실제로 검색+프리뷰+인용의 조합. 단 E2E 정확도 수치 부재 — EvidenceLedger가 답변 품질을 얼마나 끌어올리는지는 미측정.
- **액션**: MCP 연동 후 볼트 위키 대상 스모크 → 증거 장부가 실제로 답변을 고치는지 관찰.

## 관련 페이지
- [[AutoRAG-증거-장부]] — 신설 개념
- [[helix-foundry]] — 출처 역추적 계열 (12-14)
- [[에이전트-메모리-레이어]] — 로컬 문서 RAG의 기억 계층 대응
- [[Marker-Inc-Korea]] — 신설 엔티티(한국 조직)

## 원본
- 출처: https://github.com/Marker-Inc-Korea/AutoRAG
- 신뢰도: ⭐⭐⭐ (★7,016 · Apache-2.0 · README 전문 열람 · 한국 조직)

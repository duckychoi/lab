---
title: AutoRAG 증거 장부 (EvidenceLedger)
type: concept
domain: ai-news
tags: [evidenceledger, rag, verification, citation-integrity, grounded-generation, 2026-12-15-batch]
created: 2026-12-15
updated: 2026-12-15
sources: [AutoRAG.md]
reliability: medium
---

# AutoRAG 증거 장부 (EvidenceLedger)

> [!insight] 한 줄 정의 — 답변을 먼저 쓰지 않고, **검색된 증거의 장부를 먼저 만든 뒤 그 장부와 일치하는 답만** 내보낸다
> EvidenceLedger는 검색 문서별로 "이 문서가 이 질문에 무엇을 지지하는가"를 구조화 기록한 뒤, 생성 단계가 장부에 없는 수치·인용을 쓰면 **재생성**을 강제한다. 생성 후 검증(post-hoc fact-check)과 반대로 **생성 이전에 허용 증거를 고정**하는 게 특징.

## 2026-12-15 — 신설: [[AutoRAG]] 표본

> [!insight] AutoRAG(TS)의 2단계 구조
> ① 검색(EvidenceLedger 구성) → ② 답변 생성 + **장부 대조 → 불일치 시 재생성**. 볼트 맥락: [[AutoRAG-증거-장부]]는 볼트가 오래 추적해 온 **환각 계층 문제**([[한정어-탈락]] · [[숫자검증-실측]])의 RAG 쪽 대응책 — 생성 전 고정이라는 점이 후처리 검증과 다른 축.
> 📌 [[OpenPhysics-Bench]](같은 배치)의 "프로그램 검증기 채점"과 동형 문장: **검증을 출력 뒤에 두지 않고 절차 앞에 둔다.** 장부(EvidenceLedger) = 자연어 도메인의 검증기.

> [!note] 실용성 좌표
> Lite/MCP/SDK 3모드 — MCP 모드는 볼트 파이프라인(raw→wiki)에 직결 가능 후보(actionable 등록). EmbeddingGemma 2(768d)+SPLADE+CDC 하이브리드 — [[embeddinggemma-2]] 볼트 보유 컴포넌트 사용.

> [!warning] 한계
> 재생성 강제가 실패 루프(계속 불일치)에 빠질 때의 동작은 README 범위 밖 — 단일 소스, 재현 소스 2건 추가 시 개념 승격 기준 유지.

## 관련 페이지
- [[AutoRAG]] · [[Marker-Inc-Korea]] · [[embeddinggemma-2]]
- [[한정어-탈락]] · [[숫자검증-실측]] — 환각 계층 선행 축
- [[OpenPhysics-Bench]] — "절차 앞 검증"의 동형 문장(같은 배치)
- [[ai-news]]

## 원본
- 근거 소스: [[AutoRAG]] (2026-12-15 배치) — 단일 소스 신설
- 신뢰도: ⭐⭐⭐ (README 전문 열람 · ★7,016 GitHub API 재확인 — 재생성 루프 동작은 미확인)

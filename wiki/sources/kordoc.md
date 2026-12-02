---
title: "chrisryugj/kordoc — HWP·HWPX·PDF·오피스·스캔 → Markdown, 역방향 HWPX 공문서 생성 (★3,206 · MCP 22도구)"
type: source
domain: local-llm
tags: [local-llm, rag, document-parsing, hwp, mcp, github-trending]
created: 2026-12-02
updated: 2026-12-02
sources: [https://github.com/chrisryugj/kordoc]
reliability: high
---

**GitHub**: ★3,206(볼트 12-02 실측 = 수집기 보고 일치 · Trending TypeScript 일간 +16 — 급상승 아님 · 스타 총량 기준 통과) · fork 555 · TypeScript · MIT · 생성 2026-03-28 · 최신 v4.25.39(2026-12-02T00:50Z · 12-01 하루 3회 릴리스)

## 핵심 인사이트
> [!insight] 한국 문서(HWP · HWPX · 스캔 PDF)를 RAG/에이전트에 넣는 문제의 사실상 첫 후보 — 단 스캔 표만은 절반이 구조로 맞다
> 공무원 출신 개발자가 만든 한국 문서 파서. 정방향(문서 → Markdown + 구조화 블록)과 역방향(Markdown → HWPX/HWP 공문서)을 모두 제공하고, MCP 22도구로 Claude Code · Cursor · Codex에 자동 등록된다.

## 도메인별 추출 (local-llm)
- **실용성**: HWP 3.x/5.x · HWPX · HWPML · PDF · XLS(X) · DOCX · PPTX · 이미지(OCR 자동) → Markdown + 구조화 블록. 역방향: 양식 채우기 `fill` · 신구대조 · 서식 보존 편집 · 개인정보 `redact` · `lint` 게이트. `npx -y kordoc setup`으로 MCP 자동 등록, 공식 MCP 레지스트리 · Claude 플러그인 디렉터리 게시.
- **README 검증 표(자기측정)**: HWPX 2,424문서 표 10,344개 구조 일치 100% · PDF 글 744쌍 글자 재현율 99.887% · PDF 표 708쌍 구조 일치 98.24% · opendataloader-bench 200문서 종합 0.965(OCR 켬 0.967) · KoOCR-Bench v2.0c 공개 877쪽 0.906.
- **지는 행**: OCR 53문서 표 구조 일치 **33/65(51%)** · HWP→HWPX 변환 속성 완전 일치 **69/232** · HWPX 렌더 글 위치 95.9% — 스캔 표는 절반만 구조가 맞으므로 검수 단계 필요.
- **Hermes 적용**: 한국 공공 · 기업 문서를 RAG에 넣는 파이프라인에 즉시 도입 후보 — 스캔 표 파싱 결과에는 검수 단계를 포함해 설계.
- **트레이드오프**: 릴리스 빈도가 매우 높음(일 1–3회) — **버전 고정 권장**.

> [!insight] [[자기제한-명시]] 긍정 사례 — 하락까지 기록하는 벤치 문서
> "표 구조 점수와 셀 내용 · 화면 재현은 별도 지표" · "중첩표 100%는 101표에 한정"을 README가 스스로 적고, docs/benchmarks.md(135KB)가 버전마다 문서별 하락 건수 · 원인을 기록 — 하락 원인까지 남기는 벤치 문서는 드문 정직 유형.

## 관련 페이지
- [[자기제한-명시]] · [[OCRia-1]] (VLM 경로 — 도구 파서 vs 모델의 대조 실험 상대) · [[local-llm]]

## 원본
- 출처: https://github.com/chrisryugj/kordoc
- 확인 범위: GitHub API(★ · fork · 라이선스 · 릴리스) 12-02 실측 = 수집기 일치 / README 검증 표는 수집기 열람
- 신뢰도: ⭐⭐⭐⭐ (★3.2k)

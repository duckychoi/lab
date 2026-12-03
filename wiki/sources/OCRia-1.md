---
title: "llamaindex/OCRia-1 — Qwen3.5-4B 기반 문서 파싱 VLM, ParseBench 2 85.24(오픈 가중치 1위 · 전체 61개 중 7위)"
type: source
domain: local-llm
tags: [local-llm, ocr, document-parsing, vlm, rag, hf-model]
created: 2026-12-02
updated: 2026-12-03
sources: [https://huggingface.co/llamaindex/OCRia-1]
reliability: medium
---

**다운로드**: 30일 **43,218**(볼트 12-02 실측 = 수집기 일치) · 좋아요 291 · 라이선스 other(`ocria-1-license` — OpenRAIL-M 수정판) · base_model Qwen/Qwen3.5-4B · 생성 2026-11-13 · 수정 11-25 · GGUF 별도 저장소 llamaindex/OCRia-1-GGUF · 기술 보고서 arXiv 2611.00092

**파생 (12-03 추가)**: **[[OCRia-nano-1]]**(8.1M · CPU 전용 · dl30 20,043) — 본 모델에서 **증류한 1/500 크기** 파이프라인(교사 GPU 차트 77.4 ↔ 파생 차트 3.1). $2M 게이트·경쟁 서비스 조항도 승계. → 파생 축의 정확한 판독: "양자화 재포장"이 아니라 **교사-학생 증류**(판정 5 방법론 실질 변경 계열).

## 핵심 인사이트
> [!insight] 레이아웃 검출기 · OCR 엔진 · PDF 텍스트 레이어 없이 "이미지만" 읽어 문서 파싱 4B 최상위권 — 단 기업 상용은 $2M 매출 게이트가 있다
> 페이지 이미지 1장 → Markdown(표는 colspan/rowspan HTML, 차트는 데이터 포인트 표, 다이어그램은 Mermaid, 수식 LaTeX, 취소선 · 밑줄 · 체크박스 보존). 학습 100,979쪽(실제 82,943쪽 · 허용 라이선스 11개 출처).

## 도메인별 추출 (local-llm)
- **실용성**: 4B 로컬 문서 파싱 최상위권 — 소규모 · 개인 프로젝트 사용 가능. **카드 표**: ParseBench 2(4,317쪽) 85.24 — Infinity-Parser2-Pro 35B 78.50 · LightOnOCR-3-4B 78.39 · Chandra-OCR-2 77.54, 차트 77.63(dots.mocr 0.78). 독립 벤치 olmOCR-bench 표+수식 90.5 · PulseBench-Tab 84 · fr-bench-pdf2md 72.1(모두 1위).
- **지는 행**: 시각 그라운딩 85.96 < KDL-Frontier-Parser-nano-v2 **88.28**(PB2), 73.23 < 75.33(PB1).
- **트레이드오프**: 이미지 토큰 1,240 → 2,451로 늘리면 가중치 변경 없이 olmOCR +2.4점(렌더링 의존). 이 저장소 BF16은 서빙 스택보다 약 9배 느림(stock vLLM 320–330 tok/s) — GGUF 저장소 경로 권장.
- **Hermes 적용**: [[kordoc]](도구 파서)와 대조되는 모델 경로 — 한국어 공공 문서에서 양쪽 비교 테스트 후보. 추론 시 **thinking 끄기 필수**(켜면 출력 형식 깨짐).
- **액션**: GGUF 다운로드 → 개인 문서 파싱 파이프라인 테스트.

> [!insight] [[자기제한-명시]] 긍정 사례
> "ParseBench는 LlamaIndex가 관리"(자기 벤치 명시) · 경쟁 행(rakedoc-nano 등)이 리더보드상 미검증임을 명시 · 이미지 토큰 스케일업이 렌더링 의존임을 명시 · 서빙 스택 대비 9배 느림을 스스로 공개.

> [!warning] 라이선스 Attachment A — $2M 게이트
> 직전 연도 매출 또는 누적 투자 **$2M 초과 조직은 개인 · 연구 목적 외 사용 불가**, 경쟁 서비스 제공 금지. **지역 제외 조항은 없음**(`grep territor|korea|exclud` 무해당 — 수집기 확인) — [[라이선스-지역-제외]]의 이웃 사례(지역 제외는 아니지만 상용 제한).

## 관련 페이지
- [[llamaindex]] · [[kordoc]] · [[Qwen3.5-4B-3D-Coder]] (같은 base Qwen3.5-4B) · [[자기제한-명시]] · [[라이선스-지역-제외]] · [[local-llm]]

## 원본
- 출처: https://huggingface.co/llamaindex/OCRia-1
- 확인 범위: HF API(dl · 좋아요) 12-02 실측 = 수집기 일치 / 카드 표 · 라이선스는 수집기 열람
- 신뢰도: ⭐⭐⭐ (dl 43k)

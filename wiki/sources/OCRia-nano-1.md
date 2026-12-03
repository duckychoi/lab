---
title: "OCRia-nano-1 — 8.1M 파라미터 CPU 문서 파서(OCR + 표/레이아웃) (llamaindex)"
type: source
domain: local-llm
tags: [local-llm, on-device, ocr, document-parsing, cpu, distilled, onnx, wasm, llamaindex, license-gate]
created: 2026-12-03
updated: 2026-12-03
sources: [https://huggingface.co/llamaindex/OCRia-nano-1]
reliability: high
---

**모델**: https://huggingface.co/llamaindex/OCRia-nano-1 · dl30 **20,043**(누적 동일 — 볼트 API 일치) · ♥436 · trendingScore 165(트렌딩 20위) · **생성 11-03 · 수정 12-01(README 갱신 = 카드 수정 트리거)** · 라이선스 **자체 "OCRia-nano-1 Model License"**(Open RAIL-M 기반 — 카드 표기 `other`) · 기술보고서 arXiv 2611.38018 · 실행기 **LiteParse(Apache-2.0)**

## 핵심 인사이트
> [!insight] 4B 교사의 1/500 크기로 GPU 없이 문서 파싱 — 단 차트 해석은 포기
> 볼트 보유 [[OCRia-1]](4B 문서 VLM)에서 **증류한 1/500 크기** 파이프라인: 줄 검출기 0.08M + 스크립트 라우터 0.04M + 인식기 4종(**라틴 · CJK(한국어 포함) · RTL · 약 17개 기타 문자**, CTC) + LayoutNet 4.27M(표 · 행 · 열 · 셀 · 13개 레이아웃 클래스). ONNX로 **CLI · Python · Node · WASM(브라우저)**에서 CPU 실행, 모델 60–75MB.

> [!warning] 지는 행은 카드가 스스로 표기 — 교사 대비 68%, 차트는 기능 포기
> **카드 표(자기신고 · 동일 16 vCPU)**: ParseBench-2 **59.2**(Indra 55.1 · Marker 52.5 · LiteParse+Tesseract 48.7) · OmniParseBench 74.8 · BHL CER 0.048 · 1코어 4.26 ms/쪽(= 16 vCPU 27.8쪽/초). **지는 행(카드 명시)**: 처리량 27.8 < Indra 29.6쪽/초, Forms 69.8 < Indra 70.2, **차트 3.1**(전 CPU 파서 공통 — 교사 [[OCRia-1]] GPU 77.4), LiteParse+PP-OCRv6 small은 점수 59.9로 더 높음(단 5.7쪽/초), **교사 대비 87.0 → 59.2**. ParseBench-2는 **LlamaIndex 자체 벤치**(재현 명령 공개).

## 도메인별 추출 (local-llm)
- **실용성 판단**: 스캔 PDF → Markdown 표 추출 로컬 파이프라인 — GPU 0 · 모델 60–75MB · WASM 브라우저 실행. 16 vCPU 27.8쪽/초 = 실서비스 처리량 가능.
- **Hermes 적용**: 지금 당장 ChinameBot 로컬 문서 파싱에 적용 가능(한국어 CJK 인식기 포함) — 차트 해석만 불가.
- **메모리 아키텍처**: 해당 없음(파이프라인 모델 — 단일 컨텍스트).
- **트레이드오프**: 품질 59.2(교사의 68%) ↔ 처리량 27.8쪽/초 ↔ 비용 0(GPU 미사용) — 품질이 필요하면 교사 GPU 경로.
- 🔴 **라이선스(원문 직접 확인 · LICENSE 18,383B)**: Attachment A — **연매출 $2M 초과** 또는 **총 투자·부채 $2M 초과** 조직은 상용 라이선스 필요(개인·연구 제외), **"Competing Service" = 문서 파싱·OCR·텍스트/표/차트/필드 추출로 LlamaParse·LlamaCloud와 경쟁하는 서비스는 규모 무관 상용 라이선스**(제31조(b)·제66조(c)). `territor|korea` grep **0건** = 지역 제외 없음([[라이선스-지역-제외]] 이웃 사례 — [[OCRia-1]] 과 동일 게이트 구조). **라이선스 원문이 "The Licensed Code is not open-source software"라고 직접 명시.**

## 관련 페이지
- [[OCRia-1]] — 증류 교사(4B VLM · $2M 게이트 원형) · [[llamaindex]]
- [[자기제한-명시]] — 지는 행 카드 자체 표기(긍정) · [[kordoc]] — 같은 문서 파싱 축 경쟁(자기 벤치 비교 상대)
- [[라이선스-지역-제외]] — 게이트 구조 이웃($2M · 경쟁 서비스 조항)

## 원본
- 출처: https://huggingface.co/llamaindex/OCRia-nano-1
- 확인 범위: HF models API(dl 20,043 · ♥436 · trending 165 · 생성/수정일 전부 일치) · LICENSE 원문 직접 판독(18,383B — $2M 게이트 · Competing Service 조항 · territor/korea 0건 확인) · 카드 표 및 지는 행(수집기 12-03 판독) · **실행 0**
- 신뢰도: ⭐⭐⭐ (자체 벤치 한정 명시 · 재현 명령 공개 · 지는 행 전수 표기 · 실측 가능한 크기 수치)

---
title: "granite-docling-v2-2b — 페이지 이미지를 DocLang(요소 타입 · 좌표 · 읽기 순서 XML)으로 변환하는 2.2B VLM, 10개 벤치 합산 1위 주장 (IBM)"
type: source
domain: local-llm
tags: [local-llm, docling, document-parsing, ocr, vlm, mtp, rag-preprocessing, edge-ai, self-limiting]
created: 2026-12-07
updated: 2026-12-07
sources: [https://huggingface.co/ibm-granite/granite-docling-v2-2b]
reliability: medium
---

# granite-docling-v2-2b — ibm-granite/granite-docling-v2-2b

**URL**: https://huggingface.co/ibm-granite/granite-docling-v2-2b
**지표**: dl30 **12,872**(볼트 HF API 실측 2026-12-07 · 수집기 12-06 10,472 — +2,400 자연 증가) · ♥732(+151) · 트렌딩 6위(12-06) · Apache-2.0 · base ibm-granite/granite-4.0-1b(finetune) · 생성 2026-11-23 · 수정 12-04 · safetensors **2,683,522,544**(2.2B 정합)

## 핵심 인사이트
> [!insight] **"문서 전체를 HTML로 재출력하는 게 아니라, 필요한 요소만 좌표 포함 XML로 디코딩한다"**
> 한 번 생성으로 제목 · 본문 · 병합셀 표(OTSL) · LaTeX 수식 · 코드 · 그림(캡션 · 그림 속 글자 · 선택적 설명)까지 — **모든 태그 · 좌표가 단일 토큰**이라 HTML보다 토큰이 적고, `<doclang> [<table>]`처럼 필요한 요소만 디코딩 가능. MTP 3토큰 자체 드래프트로 **H100 1장 10.1쪽/초**(없으면 6.8), **MLX bf16 약 6GB · 8bit 약 4GB** — 맥북 로컬 크기. 카드 표(자체 DocLang 정답 · 자체 채점 — **"원래 리더보드와 비교 불가" 명시**): 20,502쪽 합산 1−NED **95.8**로 1위(dots.mocr 93.5 · MinerU 2.5 Pro 93.0 · 전작 258M 76.7). 🏆 [[docling]] 생태계(IBM)가 "마크다운 변환기"에서 **좌표 보존형 구조화 포맷(DocLang)** 으로 축을 옮긴 사건 — RAG 전처리에서 "인용 위치 추적"이 요구되는 흐름과 맞물린다.

> [!warning] **지는 칸** — OmniDocBench와 처리량, 그리고 비교표에 없는 PaddleOCR-VL
> OmniDocBench 1.6 **95.6 < MinerU 97.2 · dots 96.0** · DocLayNet v1 98.2 < dots 98.6 · olmOCR-Bench 98.2 < dots 98.3 · 처리량은 Nemotron 3.5 Parse(**20.4쪽/초**)보다 느림. 🟡 10개 벤치 중 2개(DocLayNet v2 · Creative Layouts)는 **비공개 내부 벤치** · 같은 날 출하된 [[PaddleOCR-VL-1.8]](자체 주장 최고)과는 **상호 비교표 없음** — 볼트에서 대조 필요([[OCRia-1]] · [[kordoc]] 계열 문서 파서 대조 축). 손글씨는 개선됐지만 인쇄체보다 부정확하다고 명시.

## 도메인별 추출 (local-llm)
- **실용성 판단**: **실배포 가능** — MLX bf16 6GB / 8bit 4GB로 맥북 로컬 실행, H100 없이도 6.8쪽/초 기대. "합산 1위" 주장은 자체 채점이라 실제 문서(한국어 스캔 포함)에서의 검증이 볼트 몫.
- **메모리 아키텍처**: RAG 전처리 축 — DocLang(요소 + 좌표 + 읽기 순서) 출력은 청킹 이전 단계의 구조 보존 파서. 토큰 효율(단일 토큰 태그)은 컨텍스트 예산 절약.
- **Hermes(ChinameBot) 적용**: YES 후보 — PDF·이미지 문서를 구조 보존으로 인제스트하는 기능이 필요하면 MLX 4bit(4GB)로 상시 상주 가능. 한국어 인쇄 문서 1건 스모크 후 판단(손글씨·복잡 표는 미검증).
- **트레이드오프**: 500M 형제([[granite-docling-v2-500m]], 18.5쪽/초) 대비 **정확도 우위(합산 95.8 vs 94.0) · 속도 열위(10.1 vs 18.5) · 다국어 확실히 우위**(MDPBench 92.5 vs 83.3) — 한국어 섞인 문서면 2B.
- **오픈소스 구현체**: Apache-2.0 · MLX 변환 공개 · 코드(추론 파이프라인)는 [[docling]] 프로젝트 쪽 — 당장 실행 가능.

## 관련 페이지
- [[IBM]] — 제작 조직(신설)
- [[docling]] · [[Docling-Project]] — 생태계(전작 258M → v2 2.2B/500M)
- [[granite-docling-v2-500m]] — 형제 모델(오늘 동시 출하)
- [[PaddleOCR-VL-1.8]] — 같은 시기 문서 파서 1위 주장 2건(상호 비교 없음)
- [[OCRia-1]] · [[kordoc]] — 볼트 문서 파서 대조 축
- [[Qwen3.8-27B]] — 카드 비교 대상군에 볼트 보유 모델군 인접
- [[자기제한-명시]] — "원래 리더보드와 비교 불가" 명시 + 지는 칸 공개(긍정 후보 판정 대기)
- [[local-llm]] — 소속 도메인

## 원본
- 출처: https://huggingface.co/ibm-granite/granite-docling-v2-2b
- 검증: 볼트 HF API 실측 2026-12-07 — **dl30 12,872 · ♥732 · safetensors 2,683,522,544 일치**(수집기 12-06 10,472 → +2,400 자연 증가) · 카드 표 수치는 수집기 판독 인용
- 신뢰도: ⭐⭐ (자체 DocLang 정답 · 자체 채점 — 벤치 2개 비공개 · PaddleOCR-VL 비교표 부재 · 본문 직접 판독 미실시)

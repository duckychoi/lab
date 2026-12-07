---
title: PaddleOCR-VL-1.8 — 0.9B 인식 모델 + PP-DocLayoutV4(사각형 박스 · 왜곡 보정 · 읽기 순서)의 2단계 문서 파서
type: source
domain: local-llm
tags: [local-llm, ocr, document-parsing, multilingual, paddlepaddle, korean-ocr]
created: 2026-12-07
updated: 2026-12-07
sources: [https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8]
reliability: medium
---

# PaddleOCR-VL-1.8 — dl30 19,160

**URL**: https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8
**지표**: dl30 19,160(12-07 볼트 HF API 실측 · 수집기 12-06 17,005 — 하루 +2,155) · ♥535(수집기 481) · 트렌딩 28위 · Apache-2.0 · safetensors 958,588,736(≈0.96B 정합) · 레포 생성 2026-08-31(자리표시) · 카드 수정 12-03 · 기술보고서 arXiv 2612.04209

## 핵심 인사이트
> [!insight] **한국어가 "소수민족 언어" 표 안에 공식 등재된 0.9B 문서 파서 — 촬영·휜 페이지(왜곡 보정)까지 한 단계로 잡았다**
> 변화의 본체는 인식 모델(구조는 1.5/1.6과 동일, 가중치만 갱신)이 아니라 **레이아웃 단계**: 촬영·휜 페이지용 사각형 회귀 + 롤·전단·원근 추정 왜곡 헤드 + 후속/선행 관계 분리 읽기 순서(D²RO). 인식 데이터는 희귀 한자 · 소수민족 문자 · 복잡 표 · 수식 중심으로 재구축. 🎯 볼트 관점에서 결정적인 한 줄은 **CMLOCRBench(17개 언어) 91.02 — 최강 기준선 0.703에 "한국어 포함"**: 스캔·사진 문서의 한국어 OCR 1순위 후보가 0.9B 크기로 나왔다는 것. [[kordoc]](스캔 표 51% 지는 행) · [[OCRia-1]](4B GPU) · [[OCRia-nano-1]](8.1M CPU) 계열 대조에 새 기준이 된다.

> [!warning] 카드에 TODO 주석 4개 잔존 — 공식 카드가 미완성 상태다
> ① 라이선스 문자열 · base_model · 데모 URL · 공개일에 "확인 필요" 주석이 그대로. ② **차트 · 도장 인식과 왜곡 보정은 기본 꺼짐**인데 벤치는 왜곡 보정을 켠 상태 — 재현 시 설정 일치 필수. ③ 카드 벤치는 전부 자체 평가이고, 아래 [[granite-docling-v2-2b]](같은 날 수집) 표에는 이 모델이 없어 **두 "1위 주장"의 직접 대조 불가** — 서로 다른 조건의 자체 채점이 경쟁하는 구조([[비매칭-비교]] 구도).

## 도메인별 추출 (local-llm)
- **실용성 판단**: 0.96B — GPU·CPU 로컬 실행 가능 크기. A100 1장 4.34쪽/초(차순위 대비 1.34–1.57배) 자체 수치. 한국어 포함 다국어 스캔·사진 문서에 즉시 시험 가능한 후보 1순위.
- **메모리 아키텍처**: 2단계 파이프라인(레이아웃 PP-DocLayoutV4 → 인식 0.9B VL) — RAG 전처리 축에서 [[docling]]·[[granite-docling-v2-2b]]와 동일 목적, 방식은 "레이아웃 회귀 + 왜곡 헤드"로 갈림.
- **Hermes(ChinameBot) 적용**: 한국어 문서 인제스트 파이프라인(스캔 PDF → Markdown) 후보 — [[kordoc]] 스모크와 3자 대조로 자리잡기.
- **트레이드오프**: 왜곡 보정 기본 꺼짐(벤치는 켬) — 실제 촬영 문서에서는 설정을 직접 켜야 카드 수치와 같아진다. 희귀 한자 1−CER 47.92→98.91은 재구축 데이터의 효과가 크다는 신호.
- **오픈소스 구현체**: Apache-2.0 · [[Baidu]] PaddlePaddle 조직 — 당장 다운로드 가능.

## 관련 페이지
- [[granite-docling-v2-2b]] — 같은 날 수집된 "10개 벤치 합산 1위" 주장 (상호 비교표에 서로 없음 — 볼트 대조 과제)
- [[kordoc]] · [[OCRia-1]] · [[OCRia-nano-1]] — 볼트 문서 파서 축 대조군
- [[docling]] · [[Baidu]] — 계열 · 조직
- [[비매칭-비교]] — 서로 다른 조건의 자체 1위 주장 관점

## 원본
- 출처: https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8
- 검증: 볼트 HF API 실측 2026-12-07 — dl30 19,160 · ♥535 · safetensors 958,588,736(수집기 12-06 dl 17,005 대비 +2,155 자연 증가, 가중치 합계 정합, 대차 없음)
- 신뢰도: ⭐⭐⭐ (dl30 19k · Apache-2.0 · 카드 표 공개 — 단 전원 자체 평가 + 카드 미완성(TODO 4))
- 한계: granite-docling-v2와의 직접 비교표 부재 — 자체 벤치 간 우열은 볼트 실행 대조로만 판정 가능.

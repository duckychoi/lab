---
title: "VisionPsy2-850M-GGUF — 0.85B 소형 VLM의 공식 GGUF, Q4 4비트 578MB로 폰·노트북 이미지 Q&A·OCR (qvac / Tether AI Research)"
type: source
domain: local-llm
tags: [local-llm, ai-news, vlm, gguf, llama-cpp, on-device, ocr, quantization]
created: 2026-12-07
updated: 2026-12-07
sources: [https://huggingface.co/qvac/VisionPsy2-850M-GGUF]
reliability: medium
---

# VisionPsy2-850M-GGUF — 4비트 578MB VLM

**URL**: https://huggingface.co/qvac/VisionPsy2-850M-GGUF
**지표**: dl30 **9,967**(볼트 HF API 실측 2026-12-07 — 수집기 12-07 관측 9,967과 **정확 동일**) · ♥75 · 트렌딩 73위 · Apache-2.0 · base **qvac/VisionPsy2-850M**(quantized — 같은 조직 공식 양자화) · GGUF 포맷(safetensors 메타 없음 정상) · created 2026-10-15 · 카드 수정 2026-12-03

## 핵심 인사이트
> [!insight] **양자화 손실을 표로 스스로 공개한 공식 GGUF — Q4_K_M-imatrix가 −0.36에 불과하다**
> Qwen3.5-0.8B 미세조정 소형 VLM(LM 약 750M + 비전 약 100M)을 llama.cpp · QVAC SDK용 GGUF로 배포. 권장 구성 Q4_K_M-imatrix + mmproj Q8 = 총 약 **578MB**. 카드 표(자체 VLMEvalKit 26개 벤치, greedy): 평균 BF16 **68.98** · Q8_0 69.00 · Q4_K_M-i **68.62(−0.36)** · Q4_0 67.48(−1.50) — 문서·OCR 77.5(DocVQA 95.5 · TextVQA 86.1 · ChartQA 82.0 · OCRBench 85.0 · OmniDocBench 69.6). 공식 배포자가 자기 양자화의 **손실 분포를 26개 벤치로 공개**한 것 자체가 정보: "Q4면 몇 점 깎인다"를 감이 아닌 표로 준다. [[원본-파생-역전]] 관점: 같은 조직 공식 양자화 — Kolibri · MiniCPM5 공식 GGUF 선례 계열(재포장형 아님 · 순위·원본 URL 병기 조건 충족).

> [!warning] 비교 대상이 자기 양자화 버전끼리뿐 — 미세조정 효과는 카드만으로 판단 불가
> 기반 Qwen3.5-0.8B나 다른 소형 VLM(SmolVLM 계열 등)과의 비교표 없음 — "미세조정이 뭘 얹었는지"가 미지수. 한계 절: 1B 미만이라 빽빽한 문서 · 긴 다단계 수학에서 환각 가능 · 고위험 자동 결정 금지 · 수치는 자체 고정 설정 기준 — 🟡 [[자기제한-명시]] 긍정 후보(한계 절 명시형) · **판정 대기**.

## 도메인별 추출 (local-llm)
- **실용성 판단**: 578MB — 폰 · 노트북에서 돌리는 이미지 Q&A · OCR 후보로 현실적 크기. DocVQA 95.5 · OCRBench 85.0은 소형 VLM 기준 강한 수치(단 자체 설정 채점). dl30 약 1만 — [[mirage]](51M · 112k dl)와 대비되는 "1B 미만 VLM" 저비용 축.
- **메모리/아키텍처**: GGUF + mmproj 분리(llama.cpp 표준) — Q4_K_M 본체 + Q8 mmproj 조합. QVAC SDK는 자체 런타임 생태계.
- **트레이드오프**: Q4_0(−1.50)과 Q4_K_M-i(−0.36)의 격차 — imatrix 캘리브레이션의 유의미성을 26벤치로 보여주는 표. 크기 대비 품질 최적점은 Q4_K_M-i.
- **오픈소스 구현체**: Apache-2.0 · llama.cpp 동작 · HF에서 직접 다운로드. 원본 qvac/VisionPsy2-850M(BF16)도 같은 조직 공개.
- **Hermes(ChinameBot) 적용**: 이미지 첨부 질의 응답의 저사양 폴백 모델 후보 — 단 [[mirage]](22MB · 구조화 JSON 전용)와 역할이 다르다: mirage는 "인식 전처리", VisionPsy2는 "VQA 대화". 한국어 성능 미확인 — 카드에 한국어 벤치 없음.
- **액션**: 기반 Qwen3.5-0.8B와의 직접 비교가 없어 품질 판단 보류 — 필요 시 26벤치 중 DocVQA·OCRBench만 로컬 스모크로 검증.

## 관련 페이지
- [[mirage]] — 같은 배치의 온디바이스 비전 축(51M 구조화 vs 850M VQA)
- [[Qwen]] — 기반 Qwen3.5-0.8B
- [[원본-파생-역전]] — 같은 조직 공식 양자화(Kolibri · MiniCPM5 공식 GGUF 선례 계열)
- [[자기제한-명시]] — 한계 절 명시(판정 대기)
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/qvac/VisionPsy2-850M-GGUF
- 검증: 볼트 HF API 실측 2026-12-07 — dl30 9,967 · ♥75 · created 2026-10-15 · GGUF(safetensors 메타 부재 정상) — 수집기 관측과 일치
- 신뢰도: ⭐⭐ (26벤치 표 공개 · 단 전원 자체 채점 + 비교 대상 부재 — 미세조정 가치 미검증)
- 한계: 기반 모델 대비 성능 미검증 — "강하다"는 판단 불가, "양자화 손실 표가 있다"까지만 사실

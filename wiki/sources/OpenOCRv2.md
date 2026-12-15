---
title: "OpenOCRv2 — 파이프라인당 50M 파라미터 미만 범용 OCR(합의형 데이터 엔진)"
type: source
domain: ai-news
tags: [ai-news, hf-paper, ocr, edge-deployment, data-engine, low-rank, recognition]
created: 2026-12-15
updated: 2026-12-15
sources: [https://huggingface.co/papers/2612.19433, https://github.com/YesianRohn/OpenOCRv2]
reliability: high
---

**논문**: OpenOCRv2 Technical Report: Towards the 2.0 Era of Open-Source General OCR Systems · arXiv 2612.19433 · HF 업보트 **30**(볼트 API 재확인) · Fudan University · 코드 공개 github.com/YesianRohn/OpenOCRv2 · HF API 초록 열람

## 핵심 인사이트
> [!insight] VLM 환각 없는 OCR — "작게 + 이종 주석기 3개 합의"가 데이터 엔진의 핵심
> 파이프라인당 **50M 파라미터 미만**: 9M 저랭크 윤곽 검출기 + 37M AR 인식기(또는 22M CTC). 데이터 엔진이 특징: **이종 주석기 3개의 예측을 인스턴스 단위로 합의** — 12M+ 이미지 → 인식 크롭 60M+ · 검출 이미지 8M+(공개 데이터 합산 90M+/9M+). 35개 과제(텍스트 스포팅 · 다국어 · 전체 페이지 · 그라운딩 · 카운팅)에서 전용 OCR 8종·VLM 7종과 비교, **AR 파이프라인이 29개 과제에서 상위 3위**(초록 주장). ⚠️ 초록이 VLM의 실패를 정직하게 명시: *"General VLMs can hallucinate text, struggle with text localization, and are difficult to deploy on edge"* — [[Unlimited-OCR]] · [[OvisOCR2]] · [[PaddleOCR-VL-1.8]] · [[olmocr]] · [[MinerU2.5]] 계열과 반대 축(VLM 통합이 아닌 **소형 전용 파이프라인**)으로 돌아온 표본. 볼트 관련: 엣지 배포 가능성 — 실용성 라인이 명시적.

> [!question] 미해결
> "상위 3위"는 정확 순위·수치를 초록이 안 준다 — 표는 본문 판독 필요. AR 37M vs CTC 22M의 정확도-속도 트레이드오프 좌표도 본문. [[한정어-탈락]] 아님(비교 명시)이지만 상대 서술형.

## 도메인별 추출
- **신뢰도**: HF 업보트 30 · 코드 공개 · 초록 열람. 데이터 규모 수치는 구체적(90M+)이고 자기 주장의 범위(29/35 상위 3)가 정직.
- **즉시 활용**: 조건부 — 레포에서 가중치·라이선스 확인 필요. 엣지/로컬 OCR 후보로 1순위 대조군([[PaddleOCR]] 대비).
- **6개월 영향**: "OCR은 VLM으로 간다" 흐름에 대한 반증 데이터 — 파라미터 50M 미만으로 29/35 상위 3이면 엣지 OCR의 경제성 좌표가 다시 쓰인다.
- **대체 관계**: 범용 VLM OCR의 대안. 문서 파싱(MinerU 계열)과는 겹침 축이 다름(텍스트 스포팅·카운팅 포함).
- **허와 실**: 규모 수치는 "생성한 크롭 수" — 품질 계수가 아니라 양. 합의 기준(3개 중 몇 개) 미명시.
- **액션**: 레포 라이선스·가중치 확인 → 로컬 문서 1건 스모크([[PaddleOCR-VL-1.8]] 대비).

## 관련 페이지
- [[Unlimited-OCR]] · [[OvisOCR2]] · [[PaddleOCR-VL-1.8]] · [[PaddleOCR]] · [[olmocr]] · [[MinerU2.5]] · [[TeleOCR]] — OCR 계열 전수
- [[Fudan-University]] — 신설 엔티티
- [[AutoRAG]] — 같은 배치, 문서→검색 파이프라인(OCR은 그 입력 계층)

## 원본
- 출처: https://huggingface.co/papers/2612.19433
- 신뢰도: ⭐⭐⭐ (HF 업보트 30 · 코드 공개 · 초록 열람 — 벤치 표 미판독)

---
title: "granite-docling-v2-500m — Granite Docling V2 소형판 0.54B, 페이지 밀도에 따라 비전 토큰을 늘리는 학습 라우터 (ibm-granite)"
type: source
domain: local-llm
tags: [local-llm, ai-news, document-parsing, docling, vlm, mlx, dense-router, ocr]
created: 2026-12-07
updated: 2026-12-07
sources: [https://huggingface.co/ibm-granite/granite-docling-v2-500m]
reliability: medium
---

# granite-docling-v2-500m — 0.54B 소형판

**URL**: https://huggingface.co/ibm-granite/granite-docling-v2-500m
**지표**: dl30 **10,122**(볼트 HF API 실측 2026-12-07 — 수집기 12-07 관측 10,122와 **정확 동일**) · ♥234 · 트렌딩 71위 · Apache-2.0 · base ibm-granite/granite-4.0-350m(finetune) · safetensors 합계 **576,574,722**(비전 157M + 디코더 387M + MTP 헤드 33M ≈ 0.577B 정합 ✓) · created **2026-07-24** · 카드 수정 2026-12-04

## 핵심 인사이트
> [!insight] **밀도 라우터 — "모든 페이지를 최대 해상도로"가 아니라 "빽빽한 페이지만 256토큰으로 재인코딩"**
> [[granite-docling-v2-2b]]의 소형 형제(같은 DocLang 출력: 요소 타입 · 좌표 · 읽기 순서 · 병합셀 표 · LaTeX · 그림 속 글자). 차이점은 학습된 **밀도 라우터**: 일반 페이지는 타일당 64토큰, 신문 · 작은 CJK 글씨 등 빽빽한 페이지만 256토큰으로 재인코딩. 결과(자체 DocLang 채점, 2B와 같은 조건): 20,502쪽 합산 1−NED **94.0** — 2B 95.8 · dots.mocr(3B) 93.5 · MinerU 2.5 Pro 93.0보다 높고 Nemotron 3.5 Parse(0.6B) 91.6 상회, 전작 258M 76.7. 처리량(H100 1장) MTP 포함 **18.5쪽/초**(2B 10.1보다 빠름). "큰 모델이 항상 이긴다"가 아니라 **라우팅으로 1/4 토큰 예산을 필요한 곳에만 쓰는 설계**가 0.54B로 3B급과 표 경쟁을 한 사례 — 온디바이스 문서 파싱의 비용 곡선을 바꾸는 방향.

> [!warning] 지는 칸: 다국어는 2B가 확실 우위 — 한국어 문서면 500M은 선택지가 아니다
> OmniDocBench 1.6 **93.6** < MinerU 97.2 · dots 96.0 · 2B 95.6, MDPBench(다국어) **83.3** < 2B 92.5 · dots 92.4 — 격차 9점대. 10개 벤치 중 DocLayNet v2 · Creative Layouts는 **비공개 내부 벤치**(2B와 동일 문제 — 합산 1위 주장의 근거 일부가 공개 검증 불가). 실용 결론: **영문 위주 대량 PDF → 500M, 한국어 섞인 문서 → 2B**.

## 도메인별 추출 (local-llm)
- **실용성 판단**: MLX에서 실사용 가능 크기(0.54B) — 영문 대량 PDF 변환용으로 맥북 로컬 실행 후보. 한국어 포함 12개 언어 지원이지만 MDPBench 83.3이라 한국어 품질은 2B 대비 크게 낮음 — 한국어 용도엔 부적합 판단.
- **트레이드오프**: 속도 18.5쪽/초(2B의 1.8배) ↔ 다국어 정확도 −9점대(2B 대비). "속도가 필요한 영문 파이프라인"에서만 우위.
- **오픈소스 구현체**: Apache-2.0 · docling 생태계([[docling]]) — HF에서 바로 다운로드 가능(dl30 10k 급 성장 중).
- **Hermes(ChinameBot) 적용**: 한국어 문서 처리엔 2B([[granite-docling-v2-2b]]) 권장 — 500M은 영문 벌크 변환 전용. RAG 전처리 파이프라인에 넣을 경우 속도 우선이면 테스트 가치 있음.
- **메타 특이사항**: 카드 created **2026-07-24** — 2B(2026-11-23)보다 **4개월 이전**. "형제 모델"이라는 서술과 달리 레포 생성 순서는 500M이 먼저였다(카드 수정 12-04 공개). [[메타데이터-부재-추론]] 관점 — 공개 시점과 생성 시점의 괴리 기록.

## 관련 페이지
- [[granite-docling-v2-2b]] — 형제 2B(같은 날 수집 · 상호 비교 없는 두 "1위" 주장 대조 대상)
- [[docling]] — DocLang 포맷 계열
- [[IBM]](신설 예정) — 제작사
- [[PaddleOCR-VL-1.8]] — 같은 날 수집된 문서 파서(직접 비교표 없음 — 볼트 대조 과제)
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/ibm-granite/granite-docling-v2-500m
- 검증: 볼트 HF API 실측 2026-12-07 — dl30 10,122 · ♥234 · safetensors 576,574,722(구성 합계 정합) · created 2026-07-24 — 수집기 관측과 전부 일치
- 신뢰도: ⭐⭐⭐ (Apache-2.0 · 카드 표에 지는 칸 전부 공개 · 단 자체 채점 + 비공개 벤치 2개 포함)
- 한계: DocLang 채점은 자체 정답·자체 채점("원래 리더보드와 비교 불가" 카드 명시) — 교차 비교는 2B 카드와 대조 필요

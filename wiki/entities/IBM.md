---
title: IBM (ibm-granite)
type: entity
domain: local-llm
tags: [entity, company, granite, document-ai, opensource]
created: 2026-12-07
updated: 2026-12-07
sources: [granite-docling-v2-2b.md, granite-docling-v2-500m.md]
reliability: high
---

# IBM (ibm-granite)

기업. HF 조직 **ibm-granite**. 볼트 최초 등재(12-07 배치) — 단 하루에 모델 2건이 동시 출하된 대형 조직 등재.

## 볼트 관측

- 🆕 **[[granite-docling-v2-2b]]** (12-07 · dl30 12,872 볼트 실측 · Apache-2.0) — 페이지 이미지 → DocLang(요소 타입·좌표·읽기 순서 XML) 변환 2.2B. 자체 DocLang 채점 10벤치 합산 1위 주장 — **"원래 리더보드와 비교 불가"를 스스로 명시** + 지는 칸(OmniDocBench 95.6 < MinerU 97.2) 공개 + 비공개 내부 벤치 2개 사용 명시([[자기제한-명시]] 긍정).
- 🆕 **[[granite-docling-v2-500m]]** (12-07 · dl30 10,122 볼트 실측 · Apache-2.0) — 0.54B 형제. 학습된 **밀도 라우터**(일반 64토큰/타일 · 빽빽한 페이지만 256토큰 재인코딩). 지는 칸 공개 — **다국어 문서는 2B가 확실히 우위**(MDPBench 83.3 < 2B 92.5).

## 🎯 패턴 — "크기 사다리 + 채점 한계 명시"

같은 날 2B + 500M을 같은 DocLang 출력 체계로 동시 출하 — **용도별 크기 사다리** 전략([[docling]] 생태계 계승). 두 카드 모두 (1) 자체 채점이라 비교 불가를 명시 (2) 비공개 벤치 사용을 명시 (3) 지는 칸 공개 — 채점 방식의 한계를 스스로 여는 문화. 🔴 한계: 자기 최강 주장("합산 1위")은 자체 채점 체계 안에서만 유효하고, 경쟁 파서(MinerU · dots · PaddleOCR-VL)와 **직접 같은 벤치 표를 공유하지 않는다**.

## 관련 페이지
- [[granite-docling-v2-2b]] · [[granite-docling-v2-500m]] · [[docling]] · [[OCRia-1]] · [[kordoc]] · [[local-llm]]

## 🔄 2026-12-07
- 등재일. 소스 2건 동시 — Granite 4.0 백본 기반(1b finetune / 350m finetune). MLX 배포(2B: bf16 6GB · 8bit 4GB)로 맥북 로컬 문서 파싱 축.

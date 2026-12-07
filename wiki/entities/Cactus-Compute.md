---
title: Cactus-Compute
type: entity
domain: local-llm
tags: [entity, company, on-device, edge-ai, runtime]
created: 2026-12-07
updated: 2026-12-07
sources: [mirage.md]
reliability: medium
---

# Cactus-Compute

온디바이스 AI 런타임 조직. 볼트 최초 등재(12-07 배치). 제품: `pip install cactus-compute` 런타임 + 전용 `.cact` 모델 포맷.

## 볼트 관측

- **[[mirage]]** (12-07 · dl30 112,429 볼트 실측 — 수집기 수치와 정확 동일 · ♥443 · Apache-2.0) — 51.3M · 2비트 22MB 온디바이스 비전 모델. 장면 설명·객체 탐지·OCR·분할·관계·선택형 판단을 구조화 JSON으로. Galaxy S26 NPU 74ms(CPU 107ms) 주장. 🏆 **자기 기능의 무용을 스스로 보고**: VQAv2 256문항에서 Mirage JSON → Qwen3-0.6B 31.3점, **추론 흔적을 빼면 33.1점** — 흔적의 이득 없음 자인([[자기제한-명시]] 신유형). 🔴 표준 벤치 0 · OCR은 라틴 문자 306자만(한글 불가).

## 🎯 dl30 vs ♥ 역전 관측

dl30 112,429 vs ♥443 — **256:1 역전**은 볼트 관측 최대급. 다운로드는 런타임 번들 설치에 포함됐을 가능성(추측 — 확인 필요) — [[계수기-배수]] "계수기마다 다른 것을 센다" 조항의 모델 카드 사례.

## 관련 페이지
- [[mirage]] · [[qvac/VisionPsy2-850M-GGUF]] 계열 소극 모델 축 · [[에이전트-메모리-레이어]] (아님 — edge 축) · [[local-llm]]

## 🔄 2026-12-07
- 등재일. 소스 1건 — 폰·웨어러블·로봇의 경량 인식 전처리 축.

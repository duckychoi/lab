---
title: Cactus-Compute
type: entity
domain: local-llm
tags: [entity, company, on-device, edge-ai, runtime]
created: 2026-12-07
updated: 2026-12-09
sources: [mirage.md, cactus.md]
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

## 🔄 2026-12-09 — 🆕 [[cactus]] 레포 (GitHub ★15,302 볼트 실측 — 수집기 정확 일치 · 오늘 +66 · 2026-02 생성 · Apache-2.0) — 조직 2번째 소스
- `pip install cactus-compute` 런타임 제품 확인: 도구 호출 · 구조화 추출(Needle 3) · **7개 언어 전사 + 단어 타임스탬프(Whistle)** · **이미지 설명(Mirage — 볼트 보유 모델이 런타임 번들 기능으로 기재됨)**. Apple Silicon은 `cactus-mlx`로 Nemotron-H CQ 체크포인트 + OpenAI 호환 서버.
- 🎯 **12-07 번들 가설의 구조적 토지 확인**: "dl은 런타임 번들 설치에 포함됐을 가능성(추측)"이었으나, 이제 런타임 제품 문서가 mirage를 내장 기능으로 실제 기재 — 가설의 구조적 근거는 확보(계수 귀속 여부는 여전히 미확정 추측). [[mirage]] dl30 112,429의 256:1 역전 해석이 한 단계 더 견고해짐.
- 🔴 "Sub-50mb"는 레포 설명 문구뿐 · README에 성능·지연 수치 없음(미검증) · **익명 사용 통계 기본 수집**(`CACTUS_TELEMETRY=0`으로 해제 — 온디바이스인데 텔레메트리 기본 ON은 트레이드오프).
- 📌 볼트 최대 dl:♥ 역전 기록은 [[Kokoro-82M]] 1,847:1로 갱신(이 엔티티의 256:1은 2위로).

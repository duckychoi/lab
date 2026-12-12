---
title: CohereLabs
type: entity
domain: video-saas
tags: [video-saas, entity, cohere, asr, speech-recognition, apache-2.0, 조직]
created: 2026-12-12
updated: 2026-12-12
sources: [cohere-transcribe-2.0.md]
reliability: medium
---

# CohereLabs

[[cohere-transcribe-2.0]](2B · Apache-2.0 · dl 18,559) 개발 조직. Cohere의 공개 모델 계열(org명 `CohereLabs`) — 정확한 조직 관계(모회사 Cohere와의 운영 구조)는 ⬜ 카드 범위에서 확인하지 못했다.

> [!insight] 🎯 **모델과 한계 목록을 같은 카드에 공개하는 조직**
> 첫 볼트 유입인 [[cohere-transcribe-2.0]]은 **Apache-2.0 전면 공개 + 비게이트**로 배포됐고, 동시에 **네이티브 스트리밍 부재 · 타임스탬프 3개 언어 평가 한정 · 4초 미만 클립 오류율 상승** 같은 제약을 카드가 직접 나열한다([[자기제한-명시]] 긍정). **"오픈 모델 1위" 주장에 "출시 시점" 한정어를 붙여둔 점**도 같은 결([[한정어-탈락]] 반대 사례 — 한정어가 살아있음).
> 📌 **2단 배포 구조**: 2.0(2.15B · dl 18,559 · ♥884) + **nano 형제**(450M · dl 14,929 · ♥472) — 같은 날(created 2026-12-04) 투입한 이중 크기 전략. Nano가 2.0 dl의 80%를 따라잡는 것은 저사양 수요의 실측 좌표.
> 📌 볼트 유입 경로: 12-11 크론 후보 "다음 후보"에 두 번 거론 → 12-12 본선 수록([[선발창-누락]]의 정방향 사례 — 후보가 결국 본선에 들어온 관측).

## 볼트가 아는 것
- [[cohere-transcribe-2.0]] — 2B ASR · Apache-2.0 · 10ms 단어 타임스탬프 · 14개 언어(한국어 포함) · HushBench 0.00% · vLLM H100 1장 4,310 RTFx
- cohere-transcribe-2.0-nano — 450M 형제(볼트 소스 페이지 없음 — 메타만 확인) · vLLM 처리량 8,120 RTFx(2.0보다 빠름)

⬜ **미확인**: 조직 규모 · 국적 · Cohere 본사 제품(A2A 등)과의 연계 · 벤치 자체 실행 원문 · 다른 공개 모델 계열.

## 관련 페이지
- [[cohere-transcribe-2.0]] — 첫 유입 소스
- [[Nemotron-3.5-Transcribe-30B-A4B]] — 볼트 보유 대형 ASR(크기 대조)
- [[Kokoro-82M]] — 오디오 생성 측 짝(TTS)
- [[자기제한-명시]] · [[한정어-탈락]] — 카드 공개 스타일 분석 근거

> [!update] 2026-12-12 신설 — 12-12 배치 HF모델 3건 중 1건으로 유입
> 볼트 HF API 실측: 2.0 dl **18,559** · ♥**884** · Apache-2.0 · created 2026-12-04 · params 2,147,302,279 — 수집기와 **정확 일치**. nano도 dl 14,929 · ♥472로 **일치**.

---
title: "magenta-realtime-3 — 실시간 오디오 입력에 맞춰 동기화된 반주를 스트리밍 생성하는 2.3B 음악 모델(Google DeepMind)"
type: source
domain: ai-news
tags: [ai-news, hf-model, music-generation, realtime, streaming, spectrostream, musiccoca, accompaniment, cc-by-4.0, google, magenta]
created: 2026-12-12
updated: 2026-12-12
sources: [https://huggingface.co/google/magenta-realtime-3]
reliability: medium
---

# google/magenta-realtime-3 — 실시간 반주 생성 2.3B

**URL**: https://huggingface.co/google/magenta-realtime-3
**지표**: dl30 **10,158** · ♥**386** · **dl:♥ ≈ 26:1** · 트렌딩 20위 · 가중치 **CC-BY-4.0 / 코드 Apache-2.0** · 비게이트 · 생성 **2026-12-07** · 파라미터 **2.3B(카드 표기 — HF API safetensors total 미제공)**

> [!insight] 핵심 인사이트 — **음악 생성 모델이 "프롬프트 구동"에서 "듣고 따라잡기"로 이동했다**
> 이전 Magenta RealTime 1 · 2가 스타일 프롬프트로 음악 스트림을 생성했다면, **3은 사용자의 실시간 오디오 입력을 듣고 그에 맞춰 동기화된 반주를 생성**하는 데 초점을 둔다 — 녹음된 트랙에 덧대는 게 아니라 **연주 중인 입력에 실시간으로 합류**하는 축. 구성:
> - **SpectroStream 코덱** — 스테레오 48kHz · 25Hz 프레임
> - **MusicCoCa 스타일 임베딩** — 텍스트 **또는 오디오 예시**로 스타일 지정
> - **2.3B 스트리밍 인코더-디코더 Transformer**(인코더 10층 · 시간 디코더 10층 · 깊이 디코더 6층)
> 프레임(40ms)마다 **입력 오디오 토큰 · 스타일 · 역할(bass · drums · other 및 조합) · 가이던스**를 받아 출력. 문맥은 **과거 입력 40초 · 과거 출력 20초**. 권장 설정: temperature 1.0 · top-k 30. 역할 지정(bass/drums/other)은 "반주"를 실무적으로 다룰 수 있게 만든 인터페이스다.

> [!warning] 🟡 정량 벤치 · 지연 수치가 카드 열람 범위에 없다
> **"온디바이스 실시간"이라고 하나 요구 기기 사양을 확인 못 함** — 실시간성의 검증 가능한 근거가 열람 범위에 없다. 주로 **연주곡(instrumental) 데이터로 학습**(보컬 포함 생성 성능 미판정) · 한계는 v1과 유사하다고 기재(**세부 미열람**) · **출력물 권리 침해 책임은 사용자에게 있다**는 이용 조건. 🔴 **이전 Magenta RealTime 1 · 2는 볼트에 페이지가 없다** — 볼트 미보유 선행작(⬜)이며, "1·2와의 비교"는 볼트 관점에서 미검증 서술이다.
> 🔴 "실시간" 주장의 기기 미기재 — [[한정어-탈락]] 판정 대기 유형(기종 · 장수 미기재). 초록/카드만 확인, 본문 미열람.

## 도메인별 추출 (ai-news)
- **실용성 판단**: **라이브 잼 · 인터랙티브 음악 도구용** — **영상 BGM 일괄 생성 용도와는 성격이 다르다**(입력 동기화가 핵심 가치라, 독립 BGM 생성에는 오버스펙 + 문맥 제약(입력 40초)이 불리하게 작동). CC-BY-4.0 가중치는 상업 이용 가능(권리 침해 책임은 사용자 부담 조건 별도).
- **구조 노트**: 인코더-디코더 분리 + 깊이 디코더 병렬 구성 — 스트리밍 음악 모델의 아키텍처 레퍼런스. MusicCoCa로 "텍스트 or 오디오 예시" 양쪽을 스타일 조건으로 받는 인터페이스는 few-shot 음악 스타일 지정에 쓸 수 있는 형태(성능 미검증).
- **오디오 축 위치**: 같은 배치 [[cohere-transcribe-2.0]](STT) · [[Kokoro-82M]](TTS)와 함께 오디오 생성-이해 축이 한 배치에 모인 사례.

## 관련 페이지
- [[Google]] — 제작 조직(Google DeepMind)
- [[cohere-transcribe-2.0]] · [[Kokoro-82M]] — 같은 배치 오디오 축(STT · TTS)
- [[한정어-탈락]] — "온디바이스 실시간" 기기 미기재 판정 대기
- [[ai-news]] — 소속 도메인

## 원본
- 출처: https://huggingface.co/google/magenta-realtime-3
- 검증: **볼트 HF API 실측 2026-12-12 — dl 10,158 · ♥386 · CC-BY-4.0 · 비게이트 · 생성 2026-12-07** — 수집기 값과 **정확 일치** · safetensors.total 미제공(2.3B는 카드 표기 그대로)
- 확인 범위: HF API 메타 + **수집기 카드 판독 인용**(카드 본문 직접 판독 미실시) · Magenta RealTime 1·2 미보유(비교 불가) · 미실행
- 신뢰도: ⭐⭐ **medium** — 지표는 API 독립 검증, 카드 내용·아키텍처는 수집기 인용 의존 + 성능·지연 수치 0건

---
title: "higurashi-ai/Haru-4B — 133 ms 프레임 단위로 듣고 동시에 말하는 9개 언어 풀듀플렉스 음성 베이스 모델(한국어 포함 · 품질 벤치 0)"
type: source
domain: local-llm
tags: [local-llm, on-device, speech, full-duplex, tts, korean, gguf]
created: 2026-12-01
updated: 2026-12-01
sources: [https://huggingface.co/higurashi-ai/Haru-4B]
reliability: medium
---

# Haru-4B — 풀듀플렉스 음성 대화 베이스 모델

**URL**: https://huggingface.co/higurashi-ai/Haru-4B
**지표(볼트 2026-12-01 API 실측)**: 원본 dl **12,732**(수집기 11-30 11,803 → +929) · ♥ **1,285**(1,227 → +58) · 생성 2026-11-12 · 수정 11-13(전부 일치) · **speech.cpp용 GGUF(sakasegawa/Haru-4B-GGUF) dl 56,693**(수집기 53,236 → +3,457) · ♥131(97 → +34) — **순위는 GGUF · URL은 원본**(Kolibri 선례 4번째 → [[원본-파생-역전]]) · 코드 `higurashi-ai/Haru` ★ **913**(수집기 888 → +25 · Apache-2.0)

## 핵심 인사이트
> [!insight] **듣기와 말하기를 한 위치에 합산한 풀듀플렉스 — 그러나 품질 벤치가 0이다**
> Qwen3.5-4B 텍스트 백본에 사용자 음성 · 모델 음성 · 모델 텍스트를 **한 위치에 합산**해 7.5 Hz(**133 ms**)마다 듣기와 말하기를 동시에 한다. 음성은 프레임당 64차원 연속 잠재값, 4층 MLP + MeanFlow **1스텝 샘플링**(이산 오디오 토큰 · 별도 오디오 트랜스포머 없음 — 구조가 단순한 것이 특징). 실제 음성 4,000만 시간 사전학습, 텍스트 캐릭터 카드 + 3초–3분 참조 음성으로 목소리 지정(음성 복제 — **권리 있는 목소리만 사용하라고 카드가 명시**). 공식: MacBook 종단 지연 ≈65 ms, NVIDIA GPU 약 12 GB.

> [!warning] 🔴 품질 벤치 수치 없음 + GGUF 실측의 붕괴 구간 (수집기 판독 인용)
> - **Full-Duplex-Bench · WER · MOS · Moshi 비교 0건**(수집기가 원본 카드 전문 · 기술 블로그 본문 grep 확인 — 레퍼런스에 Moshi만 인용). 구조 · 지연은 상세하나 **품질은 전무** — 벤치 없는 풀듀플렉스 비교 불가
> - GGUF 카드 실측(speech.cpp · 화면 잠금 · 3회 중앙값): M5 Metal Q8_0 스텝 60 ms(RTFx 2.20) · F16 89 ms · RTX 2080 Vulkan Q4_K 26 ms — **Q6_K 이하는 공식 8비트보다 오차가 크고, Q4_K는 "텍스트가 구두점 · 깨진 문자 나열로 무너짐"**
> - 화면이 켜져 있으면 M5 F16 스텝 92–108 ms — **133 ms 한계에 근접** · ARM CPU에서 F16은 반정밀 누적 오버플로
> - ✅ **[[자기제한-명시]] 양성**: 카드가 스스로 *"연구용 사전학습 베이스 — 사실 신뢰 불가 · 지시 따르기 안 됨"* 명시
> - 📌 133 ms 프레임 vs M5 Q8_0 60 ms 스텝 — RTFx 2.20이 무슨 뜻인지(프레임당 스텝 시간 vs 실시간 배율)는 카드 문맥상 스텝 시간 해석이 유력하나 볼트 미확정

## 도메인별 추출 (local-llm)
- **신뢰도**: ⭐⭐ — dl은 GGUF가 원본의 4.5배(사용은 많다) · 품질 벤치 0 · 카드 자인 "사실 신뢰 불가" · 생성 한 달 만에 ♥1,285
- **실용성 판단**: **서비스 투입 전 미세조정 필수**(카드 자인) — 실시간 음성 대화 **연구용 베이스**. 9개 언어 한국어 포함이 볼트 관점의 유일한 희소 가치
- **메모리/아키텍처**: 연속 잠재값(64차원) + 1스텝 MeanFlow — 이산 오디오 토큰 파이프라인([[speech-to-speech]] 축)과 다른 접근
- **Hermes 적용**: 한국어 풀듀플렉스 음성 인터페이스 후보 — 단 미세조정 전까지는 프로토타입 단계
- **트레이드오프**: 지연(133 ms 프레임 · M5 60 ms 스텝) vs 품질 미측정 vs Q4_K 텍스트 붕괴 — 양자화 선택지가 사실상 Q8_0 이상
- **오픈소스 구현체**: https://github.com/higurashi-ai/Haru (★913 · Apache-2.0) · GGUF: sakasegawa/Haru-4B-GGUF
- **액션**: star — Full-Duplex-Bench 계열 벤치 결과 등장 시 재방문([[자기제한-명시]] 카드 문구 변화도 추적)

## 관련 페이지
- [[higurashi-ai]] — 소속 (🆕 엔티티 · HF 조직 실측 2모델)
- [[자기제한-명시]] — "연구용 베이스 · 사실 신뢰 불가" 자인
- [[원본-파생-역전]] — 순위는 GGUF · URL은 원본 4번째
- [[speech-to-speech]] — 음성 대화 축 대조
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/higurashi-ai/Haru-4B · https://github.com/higurashi-ai/Haru
- 검증: 볼트 HF models API(2026-12-01) 원본 dl 12,732 · ♥1,285 · 생성/수정일 일치 · GGUF dl 56,693 · GitHub API ★913. GGUF 실측 수치 · 품질 벤치 부재 확인은 수집기 11-30 판독 인용. 🔴 라이선스: 수집기 "Apache-2.0(코덱 VibeVoice 토크나이저 MIT)" — HF API fields=license 미반환([[무응답-오귀속]])으로 볼트 직접 확인 불가
- 신뢰도: ⭐⭐ (품질 벤치 0 · 카드 자인 연구용 · 구조/지연 정보는 상세)

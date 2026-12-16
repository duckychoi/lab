---
title: "Handy — 완전 오프라인 데스크톱 받아쓰기(무음 필터 + 로컬 Whisper/Parakeet)"
type: source
domain: local-llm
tags: [local-llm, on-device, asr, dictation, whisper, parakeet, vad, rust, 데스크톱]
created: 2026-12-16
updated: 2026-12-16
sources: [https://github.com/cjpais/Handy]
reliability: high
---

**레포**: cjpais/Handy · ★**42,791**(볼트 GitHub API 재확인 · 당일 +159 · 12-16 트렌딩 1위) · Rust · MIT · 생성 2025-02-13 · push 12-09 · 포크 4,090 · 오픈이슈 189

## 핵심 인사이트
> [!insight] 받아쓰기를 "클라우드 API 과금 서비스"에서 "OS 단축키 뒤에 숨은 시스템 기능"으로 만든 완성형
> 단축키 → 말 → 현재 포커스된 입력창에 바로 붙여넣기. **Silero VAD로 무음 구간을 먼저 잘라내** 불필요한 전사를 막고, 엔진은 **Whisper(Small~Large · GPU 가속) 또는 CPU 최적화 Parakeet V3**(언어 자동감지) 중 선택. 음성이 외부로 전송되지 않는 것이 설계 원칙. 홀드/토글 모드, 후처리 토글(프롬프트로 출력 다듬기), `--toggle-transcription` 등 CLI 원격제어(베타), Raycast 연동. Windows·macOS·Linux 전부 지원.

> [!warning] 정확도 수치 부재
> README에 WER·지연시간 등 **정량 수치가 전혀 없다** — "오프라인이고 잘 된다"는 수준의 서술. 엔진 선택(Whisper vs Parakeet)의 품질·속도 트레이드오프도 사용자 몫. ★4.2만은 도구의 채택 신호이지 품질의 증거가 아니다([[스타-근거-비동행]]).

> [!note] 실용성 좌표
> 대본·메모·커밋 메시지 음성입력용으로 **설치 즉시 쓰는 수준**. 볼트 작업 방식(텍스트 입력 다수)과 직결 — 로컬 전사 파이프라인([[Libra-TTS]] 한국어 WER 2.08%와 반대 방향: TTS 출력 ↔ ASR 입력)의 입력 단 후보. Parakeet V3 CPU 최적화는 GPU 없는 환경의 온디바이스 전사 경로.

## 도메인별 추출 (local-llm 템플릿)
- **실용성 판단**: 실배포 가능 — 설치형 앱(GUI). 하드웨어: GPU 없어도 Parakeet V3 CPU 경로. 지연시간 수치 미공개.
- **메모리 아키텍처**: 해당 없음(전사 도구) — 단, 무음 구간을 VAD로 선제 삭제하는 "처리량 절약"은 [[에이전트-메모리-레이어]]의 "안 들을 것을 걸러낸다"와 동형.
- **Hermes 적용**: 음성 입력 인터페이스가 필요한 봇의 전사 백엔드 후보. 단 로컬 앱이라 서버 자동화엔 CLI 베타 경로 필요.
- **트레이드오프**: 오프라인·프라이버시(음성 비전송) ↔ 정확도 수치 미검증·후처리 품질 미공개.
- **오픈소스 구현체**: 본체가 바로 구현체(Rust · MIT). Silero VAD + Whisper/Parakeet 조합 레퍼런스로 읽을 가치.

## 관련 페이지
- [[serena]] · [[deja-vu]] — 같은 배치 "역할 분해" 축(도구·기억이 모델 밖 계층으로)
- [[Libra-TTS]] — 음성 축 반대 방향(TTS)
- [[에이전트-메모리-레이어]] — VAD 선제 필터의 동형 구조
- [[바이브코딩]] — 볼트 워크플로 입력단(커밋 메시지·메모) 후보

## 원본
- 출처: https://github.com/cjpais/Handy
- 신뢰도: ⭐⭐⭐ (GitHub API 실측 · MIT · 트렌딩 1위 — 단 정확도 수치 0)

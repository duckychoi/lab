---
title: "inworld/voice-isolator — 48 kHz 풀밴드 음성 분리 64M · 스트리밍 58M(룩어헤드 20 ms) — 자기 벤치를 스스로 한계 선언한 사례"
type: source
domain: local-llm
tags: [local-llm, speech-separation, streaming, realtime, audio, self-limiting]
created: 2026-12-01
updated: 2026-12-01
sources: [https://huggingface.co/inworld/voice-isolator]
reliability: medium
---

# voice-isolator — 풀밴드 음성 분리 모델

**URL**: https://huggingface.co/inworld/voice-isolator
**지표(볼트 2026-12-01 API 실측)**: dl **28,393**(수집기 11-30 25,148 → +3,245) · ♥ **1,126**(1,091 → +35) · Apache-2.0(코드 · 가중치 — 수집기) · 생성/수정 2026-11-14 **단일 커밋**(볼트 lastModified 11-14T02:14:37Z 일치) · 코드 `inworld-ai/voice-isolator` ★ **535**(수집기 531 → +4)

## 핵심 인사이트
> [!insight] **[[자기제한-명시]] 강한 사례 — 자기 벤치의 3중 한계를 README가 스스로 선언**
> STFT 밴드 분할(46밴드) + 듀얼패스 블록 7개(어텐션 4 · [[Mamba4]] 3)로 복소 마스크 + 잔차를 내는 음성 분리기. 오프라인 v1(**64.0M** · 8초 청크)과 실시간 v1-realtime(**58.2M** · 인과 · 룩어헤드 20 ms → 알고리즘 지연 63 ms) 2종. 약 1만 시간 학습. 입력에서 분리 음성을 빼면 **배경음 · 반주 잔여 추출**도 가능. 자체 VIBE 벤치 Denoising 보드: Inworld **0.768** · realtime **0.718** · ClearerVoice MossFormer2_SE_48K 0.695 · resemble-enhance 0.646 · FastEnhancer-L 0.589 · DeepFilterNet3 0.510.
> ✅ bench/README가 스스로 명시: **① 벤치 관리자와 모델 제작자가 같고 체크포인트를 이 점수를 보며 골랐다 ② 평가셋 비공개라 외부 재계산 불가 ③ 36개 항목은 학습 데이터 화자와 겹칠 수 있다** — 자기 채점의 이해충돌을 전부 공개한 모범 사례([[Nemotron-3-Diarization]] 참조 라벨 공개 계열).

> [!warning] 지는/약한 점 + 🔴 미확인 보드
> - **realtime 0.718 vs ClearerVoice 0.695 — 격차 0.023은 자기 규칙("0.03 미만은 동률")상 동률** — "realtime 최고"로 읽으면 오독
> - 복원(restoration) 보드 SVG는 조회 실패(15바이트 — **수치 미확인**)
> - v1은 대역 복원 불가(v2 예정) · 비슷한 음량의 두 화자는 **둘 다 남김**(화자 분리가 아님 — 노이즈 분리임)
> - 소형 GPU 미검증 — 카드 검증 목록은 A100 · H100 · B200 · B300 · CPU뿐
> - 라이선스 Apache-2.0은 수집기 보고 — HF API 직접 확인 불가([[무응답-오귀속]])

## 도메인별 추출 (local-llm)
- **신뢰도**: ⭐⭐⭐ — Apache-2.0 · dl 2.8만 · 자기 한계 3중 명시 · 수치는 자기 채점이라 방향 신뢰, 절대값 불신
- **실용성 판단**: **쇼츠 · 인터뷰 음성 정리에 바로 쓸 수 있는 로컬 도구** — 58M 모델 · CPU 지원 · Apache-2.0. 볼트 음성 체인([[speech-to-speech]] · [[pyannote-segmentation-3.0]])에 노이즈 제거 단계로 붙일 수 있는 자리
- **메모리/아키텍처**: 듀얼패스 블록 7개 중 **Mamba 3** — 소형 오디오 모델에 하이브리드 어텐션/Mamba가 표준이 되는 흐름의 또 사례([[Mamba4]])
- **트레이드오프**: 오프라인 0.768 vs realtime 0.718(자기 규칙상 동률) — 실시간 요구가 없다면 v1 · 지연 예산이 있으면 realtime(63 ms)
- **오픈소스 구현체**: https://github.com/inworld-ai/voice-isolator (★535 · Apache-2.0)
- **액션**: 볼트 샘플 1개(배경음 있는 인터뷰)로 자체 확인 — 자기 채점 벤치라 자체 샘플이 유일한 판단 근거

## 관련 페이지
- [[자기제한-명시]] — 자기 벤치 3중 한계 자발 선언(양성 · 강한 사례)
- [[inworld]] — 소속 (🆕 엔티티 · HF 조직 2모델)
- [[Mamba4]] — 하이브리드 블록 구성
- [[pyannote-segmentation-3.0]] — 볼트 음성 체인 기존 부품
- [[Nemotron-3-Diarization]] — 참조 라벨 공개(투명성) 계열 대조
- [[local-llm]]

## 원본
- 출처: https://huggingface.co/inworld/voice-isolator · https://github.com/inworld-ai/voice-isolator
- 검증: 볼트 HF models API(2026-12-01) dl 28,393 · ♥1,126 · 단일 커밋 일치 · GitHub API ★535. VIBE 벤치 수치(SVG 판독) · 자기제한 문구 · 미확인 보드는 수집기 11-30 판독 인용
- 신뢰도: ⭐⭐⭐ (Apache-2.0 · 자기 채점 명시 — 방향 신뢰 · 절대값 자체 샘플 확인 필요)

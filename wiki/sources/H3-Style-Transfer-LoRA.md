---
title: H3-Style-Transfer-LoRA — MiniMax H3 Ref2VA용 스타일 전이 LoRA (🔴 지역 제외 라이선스 승계 · 한국 사용 불가)
type: source
domain: video-saas
tags: [video-saas, lora, minimax-h3, style-transfer, territorial-exclusion, comfyui, no-benchmark]
created: 2026-12-05
updated: 2026-12-05
sources: [https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA]
reliability: low
---

# Ashmotv/H3-Style-Transfer-LoRA — 🔴 한국·미국 사용자는 라이선스상 사용 범위 밖

**URL**: https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA
**지표(2026-12-05 볼트 API 실측)**: dl30 **15,854**(수집기 12-04 12,919 → +2,935) · ♥ **281**(+46) · trendingScore 80.5 · license **other**(minimax-community-license) · base **MiniMaxAI/MiniMax-H3** · 생성 2026-11-25

## 핵심 인사이트
> [!insight] 🏆 **[[라이선스-지역-제외]] 12번째 — 그리고 규약이 두 번 작동한 사례**
> LICENSE가 **MiniMax 커뮤니티 라이선스 그대로 승계** — *"Excluded Territories means the European Union, the United Kingdom, the Republic of Korea and the United States"* (수집기 LICENSE 원문 확인). H3 계열 누적 12번째(파생 9 + 추론 엔진 FreeVideo + 서드파티 어댑터 pi-H3 + 의존성 기반 TE-PK + 본 건). 🏆 **두 층의 규약 이행**: ① 12-03 볼트 판정 4가 "[[라이선스-지역-제외]] 확인 후 판단"을 지시 ② 수집기가 다음 배치에서 **LICENSE 원문을 직접 확인**하고 ③ 경고 표기 후 수록 — **볼트 지시 → 수집기 검증 → 경고 병기** 사이클이 1배치 만에 완주했다(11-12 요청 당시 파생 모델 누락 문제의 정반대 궤적). ⚖️ **스타일 전이는 캐릭터 전이와 다른 권리 축이다** — 화풍만 옮기는 이 LoRA와 주체를 옮기는 [[MiniMax-H3-Character-Swap-LoRA]]는 기술적으로 다르지만 **라이선스는 동일하게 승계**된다 — 기능이 가벼워져도 원본 제약은 그대로.

## 도메인별 추출 (video-saas)
- **프롬프트 패턴**: 스타일 참조(이미지·영상) + 내용 프롬프트 → 참조의 **주체가 아닌 화풍만** 옮겨 새 영상 생성. 트리거 `Styl3_transf3r` + 학습 캡션 형식 필수, 프롬프트에 스타일 키워드 덧붙임 권장. **8스텝이면 스타일이 약해진다**고 명시(28스텝 · 672×384 · 73프레임 공개 설정).
- **워크플로우**: 파일 4종 — DiffSynth-Studio rank16(강도 1.0) · AI-Toolkit rank4(단독 1.25–1.6) · **두 LoRA 랭크 연결 실험 병합 2종**(rank20, "소규모 내부 테스트셋만 평가" 자인) · ComfyUI `MiniMaxH3ReferenceToVideo` 노드 공개.
- **경쟁 우위 빈틈**: 정량 평가 0건(예시 영상만) — 스타일 충실도·주체 보존 수치 전무. 기술 참고용으로만 기록.
- 🔴 **국내 결론**: 사용 범위 밖 — **actionable 미등록**(보류 판정). 워크플로 참고는 라이선스와 무관하게 기록 가치 있음.

## 관련 페이지
- [[MiniMax]] · [[MiniMax-H3]] — 원본 라이선스 체인
- [[라이선스-지역-제외]] — 12번째 사례
- [[MiniMax-H3-Character-Swap-LoRA]] — 기능 반대(주체 전이 vs 화풍 전이)·라이선스 동일 승계 대조
- [[video-saas]]

## 원본
- 출처: https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA
- 검증: HF API 실호출(2026-12-05 — dl·likes·license(other)·base·생성일 일치) · LICENSE 지역 제외 원문은 수집기 12-04 확인(H3 계열 3종 동일 문언 이력과 부합)
- 신뢰도: ⭐ (dl 1.6만 실측 · 커뮤니티 LoRA · 정량 평가 0건 · 🔴 국내 사용 불가)

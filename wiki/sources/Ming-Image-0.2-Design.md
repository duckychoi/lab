---
title: "inclusionAI Ming-Image-0.2-Design — 6B DiT 그래픽 디자인 T2I, 재포장이 원본의 154배 다운로드"
type: source
domain: video-saas
tags: [video-saas, t2i, design, comfyui, open-weights, hf-model]
created: 2026-12-02
updated: 2026-12-02
sources: [https://huggingface.co/inclusionAI/Ming-Image-0.2-Design]
reliability: medium
---

**다운로드**: 원본 inclusionAI/Ming-Image-0.2-Design 30일 **1,623**(볼트 12-02 실측 — 수집기 1,300) · 좋아요 354 · trendingScore 112.5(트렌딩 15위) / 재포장 Comfy-Org/Ming-Image **249,259**(볼트 12-02 실측 — 수집기 231,794 · 누적 451,499+) → 원본 대비 약 **154배**. MIT(LICENSE 본문 지역 제외 조항 `territor|korea|exclud` 0건 — 수집기 확인) · 원본 생성 2026-11-25 · 수정 11-26 · 코드 inclusionAI/Ming-Image

## 핵심 인사이트
> [!insight] "순위는 재포장 · URL은 원본" 선례의 5번째 — 6B 디자인 T2I의 실제 유통은 ComfyUI 생태계를 통해 일어난다
> 0.2 가중치(11-26, bf16 · int8_convrot · w4a8 텍스트 인코더) 추가 + 11-27 파일명 수정이 트리거. 볼트 [[원본-파생-역전]] 판정: Kolibri 선례(순위는 파생, URL은 원본)의 비공식 재포장 확장에 동의 — 원본 카드에 정보가 있고 원본이 파생의 존재 조건이기 때문.

## 도메인별 추출 (video-saas)
- **기능 벤치마킹**: 6B DiT 기반 디자인 이미지 생성(텍스트 인코더 Ling-mini-2.0 계열). 0.1 대비 복잡한 구도 · 조명 · 텍스트 렌더링 개선 주장. 이커머스 히어로 이미지 · UI 시안 · 공간 렌더링 용도. 형제 0.1-Design-Layer는 디자인 이미지를 RGBA 투명 레이어로 분해, 0.2는 캐릭터 파츠 단위 분해까지.
- **프롬프트/파라미터**: 권장 2048×2048 · 12스텝 · CFG 1.0 · BF16. 검증 하드웨어 **80 GiB GPU 1장**(Comfy-Org int8 · w4a8 파일이 저VRAM 경로).
- **허와 실**: 🔴 **수치 벤치 0건**(원본 카드 전문 · Comfy-Org 카드 확인) — 근거는 "Artificial Analysis T2I v2.1 오픈웨이트 종합 1위(11-25 기준, 'preliminary' 11-23 평가)" 순위 주장 1줄뿐, 점수 · 비교 모델 미기재.
- **크리에이터 인사이트**: 워크플로우 통합은 ComfyUI 경로가 사실상 표준 — 다운로드 154배 격차가 그 증거. SaaS에 넣는다면 Comfy-Org 재포장 파일 기준으로 검증.
- **경쟁 우위 빈틈**: 영문 텍스트 렌더링이 강조점 — 한글 렌더링은 미확인이라 자체 테스트 필요.
- **액션**: 영문 텍스트가 들어간 썸네일 · 배너 · UI 목업 로컬 생성 후보. 실사용 전 자체 테스트.

> [!warning] 검증 하드웨어 80GB · 벤치 부재
> 80 GiB GPU 1장이 권장 검증 환경 — 저VRAM은 int8/w4a8 경로로 우회. 품질 근거는 제3자 순위 1줄뿐이라 도입 판단은 자체 벤치가 필요.

## 관련 페이지
- [[inclusionAI]] · [[Comfy-Org]] · [[원본-파생-역전]] · [[MAGI-2-preview-NVFP4]] · [[video-saas]]

## 원본
- 출처: https://huggingface.co/inclusionAI/Ming-Image-0.2-Design (재포장 https://huggingface.co/Comfy-Org/Ming-Image)
- 확인 범위: HF API(다운로드 · 좋아요) 원본·재포장 12-02 실측 / 카드 내용 · 라이선스 grep은 수집기
- 신뢰도: ⭐⭐⭐ (재포장 dl 249k · 원본 1.6k)

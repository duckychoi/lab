---
title: Unlimited-SVG — 이미지를 편집 가능한 SVG로 다시 그리는 3.3B MoE (DeepSeek-OCR 기반)
type: source
domain: video-saas
tags: [video-saas, svg, moe, ocr-encoder-reuse, baidu, asset-generation, no-benchmark]
created: 2026-12-05
updated: 2026-12-05
sources: [https://huggingface.co/baidu/Unlimited-SVG]
reliability: medium
---

# baidu/Unlimited-SVG

**URL**: https://huggingface.co/baidu/Unlimited-SVG · GitHub baidu/Unlimited-SVG ★2,694
**지표(2026-12-05 볼트 API 실측)**: dl30 **23,118**(수집기 12-04 20,060 → +3,058) · dlAll 동일(11-25 생성) · ♥ **1,845**(+174) · trendingScore **1,534** · MIT · 생성 2026-11-25 · safetensors **3,336,106,240 파라미터(수집기 값 정확 일치)**

## 핵심 인사이트
> [!insight] **OCR 인코더의 역방향 재활용 — "이미지 → 압축 토큰" 파이프라인이 "이미지 → 구조화 코드"가 됐다**
> DeepSeek-OCR의 DeepEncoder로 2048×2048 이미지를 **비전 토큰 1,024개**로 압축하고, MoE 디코더가 토큰당 **~0.5B만 활성화**(총 3.3B)해 **1만 토큰 이상의 긴 SVG 코드**를 생성 — CAD·다이어그램·차트·자연 사진을 구조화된 편집 가능 SVG로 재작성. 🎯 **[[video-saas]] 관점**: 모션그래픽·자막·도식 자동화에서 "편집 가능한 벡터 에셋"은 비디오 파이프라인의 빈틈이었고, 이 모델은 그 빈틈을 **로컬 GPU 단일 모델**로 노린다. 권장 온도 가이드(정밀 도면 0–0.3 · 사진 0.5–0.8)·최대 생성 30,000 토큰(카드 예시)까지 문서화돼 있다.

> [!warning] 🔴 **모델 카드 정량 벤치마크 0건 — 성능 주장은 인용 불가**
> 정확도·속도·비교 수치 없음. *"GPT-6.2 Astra · Claude Fable 5.2 같은 무거운 API 대신 로컬로"* 라는 서술만 존재. ⚖️ **볼트 규칙 적용 — "주장 없음 + 근거 없음"은 신뢰도 감점이 아니라 성숙도 문제다**([[자기제한-명시]] 09-18 규칙) — 단 "API 대신 로컬로"는 이미 **성능 암시 주장**이므로, 근거 없는 주장이 0.5건 존재한다. 품질 판단은 자체 측정만이 유일한 길 → actionable 등록(중간). 실행 요건: x86-64 Linux · BF16 GPU · `trust_remote_code` · **transformers 4.46.3 고정** · vLLM은 DeepSeek-OCR 프로세서 파일 직접 패치 필요 — 종속성 고정이 곧 유지보수 리스크.

## 도메인별 추출 (video-saas)
- **기능 벤치마킹**: 로고·아이콘·도식 벡터화 → 영상 워크플로의 SVG 에셋 자동 생성. 난이도: transformers 고정 + trust_remote_code — 격리 환경 필수.
- **크리에이터 인사이트**: "편집 가능"이 판매 포인트 — PNG 업스케일이 아니라 구조 복원. 다이어그램→애니메이션 파이프라인의 입력층.
- **액션**: 로컬 GPU 스모크 후 벡터화 품질 자체 측정(actionable · 중간).

## 관련 페이지
- [[Baidu]] — ERNIE 멀티모달팀(같은 조직 · [[ERNIE-5.5-Flash-Preview]] 동시 도착)
- [[DeepSeek-OCR]] — 🟡 볼트 보유 여부 확인 필요(인코더 원본)
- [[자기제한-명시]] — 벤치 0건 유형 판정(성숙도 문제)
- [[video-saas]] · [[local-llm]] — 3.3B MoE 활성 0.5B(온디바이스 가능성)

## 원본
- 출처: https://huggingface.co/baidu/Unlimited-SVG
- 검증: HF API 실호출(2026-12-05 — dl·likes·trendingScore·파라미터 수·MIT·생성일 일치 · 파라미터 3,336,106,240 **정확 일치**) · 카드 본문은 수집기 12-04 판독 인용
- 신뢰도: ⭐⭐ (★2,694 · dl 2.3만 실측 · MIT · 🔴 벤치 0건)

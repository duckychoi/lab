---
title: "MediaStormBench-CameraLog — 멀티모달 모델은 메타데이터 없이 카메라 Log 커브를 맞힐 수 없다 (프레임만 최고 0.20)"
type: source
domain: video-saas
tags: [video-saas, log-curve, color-pipeline, vlm-limit, benchmark, metadata]
created: 2026-12-01
updated: 2026-12-01
sources: [https://huggingface.co/papers/2611.32172]
reliability: medium
---

# MediaStormBench-CameraLog — Log 커브 식별 벤치마크

**URL**: https://huggingface.co/papers/2611.32172 (arXiv 2611.32172 · 게재 2026-11-24)
**지표(볼트 2026-12-01 API 실측)**: 업보트 **50** (수집기 11-30 39 → +11 자연 드리프트 · 11-30 페이지 4위) · 소속 **MediaStorm Tech**(영상 제작사) · githubRepo `MediaStorm-Tech/MediaStormBench` ★ **89** (Python · Apache-2.0 · 11-23 생성) · 저자 12명 · HF 조직 모델 0개(코드 전문 조직 — 엔티티 미신설)

## 핵심 인사이트
> [!insight] **영상 SaaS 컬러 파이프라인의 절대 규칙: Log 커브 자동 판별을 VLM에 맡기지 않는다 — 메타데이터 보존이 유일한 해법**
> 실촬영 Log 클립 330개 + 그레이딩된 음성 대조 77개로 13종 Log 커브(S-Log3 · LogC3/4 · D-Log · Apple Log 등) 식별을 묻는 벤치. **프레임만 줬을 때 정확도 최고 0.20**(Gemini 3.8 Flash · Kimi K3.1 Pro) — **"항상 D-Log" 찍기 0.16, 무작위 0.06과 거의 차이 없음**. Claude Opus 5.5 0.13 · Qwen3.8-Max 0.06(무작위 수준).
> 🎯 볼트 [[video-saas]] 축에 직접 걸리는 결과다 — 업로드된 영상에서 색 공간 · Log 커브 추정을 모델에 위임하는 파이프라인은 **찍는 것과 다르지 않다**. 컨테이너 메타데이터를 파이프라인 전 구간에서 보존하는 것이 유일한 신뢰 경로. **비교군 작은 분류기는 Not-Log 판별 0.96** — 특화 소형 모델이 범용 VLM을 이기는 또 하나의 축.

**정답 보기를 지운 프로브**(수집기 판독 인용): Claude · Gemini 전 모델 **기권률 0.00 · 오답 전환 100%** — 모델이 "모른다"고 말하지 않고 **사전지식(장면 · 브랜드)으로 찍는다**는 근거. 스펙 문서 제공 시 GPT-6 Astra 0.14 → 0.27로 오르지만 **Gemini 3.1 Pro는 0.19 → 0.14로 오히려 하락** — 문서 제공이 항상 돕지 않는다([[측정도구-먼저-반증]] 인접 사례).

> [!warning] 범위
> - 영상 제작사(MediaStorm)의 **자체 워크플로우 벤치** — 평가셋 구성이 자사 프로덕션 편향 가능
> - 13종 Log 커브 외 변형(커스텀 LUT 등) 미포함 · 볼트 본문 직접 판독 0 (표 3·4는 수집기 11-30 판독 인용)

## 도메인별 추출 (video-saas)
- **신뢰도**: ⭐⭐⭐ — 업보트 50 · 실촬영 데이터 330클립 · 코드 Apache-2.0(★89) · 자사 프로덕션 편향 가능성
- **기능 벤치마킹**: 볼트 영상 파이프라인에서 색 공간 판별이 필요하면 ① 메타데이터 우선 ② 소형 특화 분류기(Not-Log 0.96) ③ VLM은 최후 + 수동 검증
- **크리에이터 인사이트**: 그레이딩 워크플로우에서 Log 소스를 잘못 판정하면 전 구간 색이 무너진다 — 자동화가 조용히 실패하는 지점
- **프롬프트 패턴**: 스펙 문서를 같이 줘도 모델마다 효과 방향이 갈린다(GPT-6 Astra +0.13 vs Gemini 3.1 Pro −0.05) — "문서 주면 맞히겠지" 가정 금지
- **경쟁 우위 빈틈**: **"메타데이터 없는 소스도 안전하게"가 SaaS 차별화 포인트** — 업로드 단계에서 컨테이너 메타데이터 검사 + 보존을 파는 것
- **액션**: 볼트 영상 체인에서 색 공간 가정 코드 점검 — 메타데이터 의존 명시화

## 관련 페이지
- [[측정도구-먼저-반증]] — 스펙 문서 제공이 역효과인 모델 존재 · VLM 기권 0(측정 도구가 찍음을 들킴)
- [[ProxyGenBench]] — 영상 파이프라인 검증 벤치 계열
- [[VibeVideoAgent]] — 영상 파이프라인 QA 루프 대조
- [[video-saas]]

## 원본
- 출처: https://huggingface.co/papers/2611.32172 · https://github.com/MediaStorm-Tech/MediaStormBench
- 검증: 볼트 HF papers API(2026-12-01) 업보트 50 · githubRepo 일치 · publishedAt 11-24 일치 · GitHub API ★89(Apache-2.0). 표 3·4 수치는 수집기 11-30 판독 인용
- 신뢰도: ⭐⭐⭐ (업보트 50 · 실촬영 330클립 · 코드 공개 · 볼트 직접 본문 판독 0)

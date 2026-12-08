---
title: "Nemotron-Labs-Image-30B-A3B — LLM(Nemotron 3 Nano, 30B 중 3B 활성)이 이산 시각 토큰을 자기회귀로 생성하는 'Pixel as Code' 이미지 모델, 하네스 포함 GenEval 92.86(NVIDIA)"
type: source
domain: video-saas
tags: [video-saas, ai-news, autoregressive-image, pixel-as-code, visual-tokenizer, nvidia, harness, agentic-visual, composite-benchmark, h100-only, unconfirmed-license]
created: 2026-12-08
updated: 2026-12-08
sources: [https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B]
reliability: medium
---

# Nemotron-Labs-Image-30B-A3B — nvidia/Nemotron-Labs-Image-30B-A3B

**URL**: https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B
**지표**: dl30 **4,610**(볼트 HF API 실측 2026-12-08 · 수집기 12-08 4,610 — 대차 0) · ♥629 · trendingScore 80위(수집기) · license other(NVIDIA 자체 라이선스) · 게이트 없음 · 생성 2026-09-24 · 최종 수정 2026-12-01

## 핵심 인사이트
> [!insight] **"이미지를 확산이 아니라 LLM이 자기회귀로 '쓴다' — 상위 하네스는 렌더 결과를 보고 수리한다"**
> [[NVIDIA]] Nemotron 3 Nano LLM(**30B 중 3B 활성**, A3B)이 이산 시각 토큰을 자기회귀로 생성하고 동봉 토크나이저(약 **642M · 16×16 패치 · 코드북 196,560**)가 이미지로 복원. 🏆 **"Pixel as Code"** — 상위 프레임워크 Nemotron-Labs-VisualCreation이 **이미지·웹페이지·프레젠테이션·문서·차트를 코드로 생성**하고 **렌더 결과를 보고 수리**하는 하네스까지 동봉. → [[코드-중간표현]] 축: [[CodeV]]가 3D 코드 대역으로 영상을 제어했다면 이쪽은 이미지·문서 전반을 코드로 — "틀린 걸 픽셀에서 고치지 않고 중간 표현에서 고친다"는 같은 방향. 벤치(카드): **GenEval 92.86**(GPT Image 2 89.00) · LongTextBench 97.98 · CVTG-2K 92.53 · WISE Verified 91.50 · BizGenEval 86.0(83.2). 토크나이저 지연은 A100에서 인코딩 41.3ms · 디코딩 37.1ms(**Emu3.5 대비 7.1배 · 10.9배**) — 이미지 입출력 오버헤드를 자기회귀 파이프라인에 쌓지 않겠다는 설계.

> [!warning] 벤치는 "하네스 포함 설정별 최고점" — 모델 단독 성능이 아니고, 개인 PC 구동 대상도 아니다
> 점수는 **후보 생성 + Super-VL 선별을 포함한 하네스 최고 설정** 기준([[복합지표-분해]] 성격 — 모델 단독 수치 미분리). **지는 칸**: GenEval2 65.43 vs GPT Image 2 81.00 · Qwen-Image-Bench 52.46(비교 상대 65.23 — 모델명 미명시) · OneIG 54.63 vs Nano Banana Pro 58.30. ⚠️ **추론 예제는 H100 80GB 4장 + vLLM + CUDA 13 전제** — 개인 PC 구동 대상 아님. 🟡 구조화 코드 모델 VisionCode는 "법무 검토 후 공개"로 미공개([[선언된-구현체-공백]]) · 데모는 임시 gradio 링크 · **상업 이용 조건은 NVIDIA 라이선스 본문 미확인**(license: other).

## 도메인별 추출 (video-saas)
- **기능 벤치마킹**: 내 SaaS에 구현하려면? ① 코드 생성 LLM(30B-A3B) ② 시각 토크나이저(642M · 코드북 196,560) ③ 후보 선별 VLM(Super-VL) ④ 렌더 검수·수리 루프. 난이도: ①은 H100 4장 전제라 서버 전용 — **이식 대상은 ②③④ 하네스 구조 자체**이고 모델은 참조 구현으로만.
- **크리에이터 인사이트**: 사용자가 원하는 것은 "문서·슬라이드·웹페이지가 **편집 가능한 형태**로 나오는 것" — 래스터 이미지는 편집 불가. 코드 생성 + 렌더 검수는 이미지 툴을 문서 제작 툴로 바꾸는 축이고, 이미지 SaaS와 프레젠테이션 SaaS의 경계를 흔든다.
- **프롬프트 패턴**: LongTextBench 97.98 · BizGenEval 86.0 — 긴 텍스트와 비즈니스 문서 레이아웃에서 강점 주장. 텍스트 렌더링이 관건인 썸네일·간판류 프롬프트에 참고 축(단, 하네스 포함 점수임을 감안).
- **워크플로우**: 후보 생성 → 선별 → 렌더 → 결과 보고 → 수리 — [[selfcorrecting-studio-engine]]·[[CodeV]]와 동일한 "생성-검증-수리 루프" 구조, 검증 대상이 문서/차트 코드라는 점만 다름.
- **경쟁 우위 빈틈**: 폐쇄형(GPT Image 2 · Nano Banana Pro) 대비 지는 벤치(GenEval2 · Qwen-Image-Bench · OneIG)가 명시 — "코드로 만드는" 차별화가 곧 품질 우위는 아니다. 개인 워크스테이션 구동 불가 제약까지 합치면 현실적 활용은 SaaS 서버측 구현.
- **디자인 레퍼런스**: 해당 없음 — 모델 카드 소스로 시각 분석 대상 아님.

## 관련 페이지
- [[NVIDIA]] — 제작 조직
- [[코드-중간표현]] — "Pixel as Code"가 속한 축(신설)
- [[CodeV]] — 같은 방향의 영상 쪽 짝(3D 코드 대역)
- [[selfcorrecting-studio-engine]] — 생성-검증-수리 루프 축
- [[복합지표-분해]] — "설정별 최고점" 벤치 해석 도구
- [[선언된-구현체-공백]] — VisionCode "법무 검토 후 공개" 미공개
- [[하네스-설계-축]] — 하네스 포함 벤치·파이프라인 구조
- [[AI-영상-생성-2026]] — 자기회귀 생성 계열 흐름
- [[video-saas]] — 소속 도메인

## 원본
- 출처: https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B
- 검증: 볼트 HF API 실측 2026-12-08 — **dl30 4,610 · ♥629 · 생성 2026-09-24 · 수정 2026-12-01 · license other(NVIDIA 자체) · 비게이트**(수집기 값과 대차 0) · 벤치·토크나이저 수치는 수집기 판독 인용
- 신뢰도: ⭐⭐ (벤치는 하네스 포함 자체 설정 최고점 — 모델 단독 미분리 · 지는 벤치 3개 병기됨 · 본문 직접 판독 미실시 · 라이선스 본문 미확인 · dl 4,610 · ♥629)
- 한계: H100 4장 전제로 수치 재현 불가 — 인용 시 "카드 인용 · 하네스 포함" 병기 · Super-VL 선별기 구성·VisionCode 공개 일정 미확인 · 상업 이용 조건은 라이선스 본문 확인 후 재판정 필요

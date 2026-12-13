---
title: Ling-3.2-flash — 560B(활성 25B) 하이브리드-리니어 MoE 멀티모달, 1M 컨텍스트
type: source
domain: ai-news
tags: [ai-news, hf-model, moe, multimodal, long-context, hybrid-linear, agent-benchmark, 전작대비]
created: 2026-12-13
updated: 2026-12-13
sources: []
reliability: medium
---

# Ling-3.2-flash (HF dl 3,786 · ♥302 · MIT)

**HuggingFace**: https://huggingface.co/inclusionAI/Ling-3.2-flash · **조직**: [[inclusionAI]]

> [!insight] 핵심 인사이트 — **개선폭이 큰 축은 "이전 모델이 0 근처였던 축"이다. 비교 분모가 대부분 자사 전작인 배치 대표 사례**
> 카드 수치 전부 **제작사 측정**이고, 비교 대상은 **대부분 전작 Ling-3.1-flash-1019**다:
> **DeepSWE 72.1%**(전작 59.7%) · **Terminal-Bench-Science 0.1 19.1%**(전작 4.3% — *"more than four times"*) · **AA Intelligence Index v5.0.2 33**(전작 30) · **GDP.pdf 전 항목 통과율 24.8%**(전작 12.6% — *"nearly twice as often"*) · **OmniDocBench 1.5 92.1**(자체 비교 7개 모델 중 최고) · **AA-Briefcase v1.1 Elo 1,534**(vs GLM-5.3-Flash 1,448).
> 🎯 **개선 배율과 절대 수준을 함께 읽어야 한다**: TB-Science "4.4배"는 4.3%→19.1%고 **19.1%는 여전히 5분의 1이다** — 전작이 낮았던 축의 개선이 가장 극적으로 보이는 구조이며([[기준선-재부상]] 의 역방향), 타사 7개 비교는 OmniDocBench 하나뿐이다.

> [!insight] 🏆 볼트 기보유 모델이 제3자 비교 표에 등장 — [[GLM-5.3-Flash]] 1,448 vs Ling-3.2-flash 1,534
> AA-Briefcase v1.1(에이전트가 원본 파일을 스프레드시트·프레젠테이션·메모로 변환하는 벤치)에서 **GLM-5.3-Flash(max effort) Elo 1,448** 가 카드 비교 축에 있다. 볼트가 보유한 [[GLM-5.3-Flash]] 소스 페이지가 처음으로 **타 제작사 카드의 비교 상대**로 기록됐다. 🔴 **주의**: 제작사가 고른 비교 축이고(자기 승리 목적) "max effort" 조건 명시는 있으나 측정 프로토콜은 미공개 — 절대 서열로 읽지 말고 **"타사 카드가 볼트 기보유 모델을 벤치마킹했다"는 생태계 좌표**로 기록한다.

## 카드 아키텍처 (표 인용)

- **Hybrid-linear MoE** — 63 KDA + 9 Gated MLA 층(비율 7:1) + dense 4층
- 총량 **560B / 활성 25B** · **라우팅 전문가 512 + 공유 1, 활성 8** · attention head 64 · 은닉 4,096
- **expert 중간 폭 1,280 < 은닉 4,096** — 전문가 폭이 은닉보다 좁고 512개 라우팅이라는 점에서 [[latent-MoE]] 정의(좁은 폭 × 수백 전문가 × 소수 라우팅)와 **구조적으로 인접하나, 카드가 'latent' 용어를 쓰지 않아 편입 판정 보류**(개념 페이지는 카드 용어 기준으로 n을 세고 있다)
- 컨텍스트 **1M**(YaRN factor 4.0 · 원본 max_position 262,144 · mrope_section [8,12,12] · video_rope true)
- MTP(다중 토큰 예측) 가중치 포함, 추론 시 기본 비활성

> [!warning] 로컬 실행 대상 아님 — 하드웨어 전제가 최상단에 있다
> SGLang 권장 레시피: **8× 141GB급 GPU(H20-3e/H200) 또는 Blackwell 4-GPU 노드(B300/GB300)**, 1M 컨텍스트(YaRN) 기준. 카드가 SGLang 쿡북(launch matrix + 검증 설정)·vLLM 명령을 제공하는 등 **배포 문서 품질은 상급**이지만, 개인 로컬 실행은 범위 밖. MIT 가중치라는 의미는 "권리"이지 "실행 가능성"이 아니다.

## 도메인별 추출 (ai-news)

- **신뢰도**: ⭐⭐⭐ — dl 3,786 · ♥302 · safetensors 572,572,234,288(≈572.6B — 560B 표기와 safetensors 총량 정합) 정확 대조. 수치 전부 제작사 측정·독립 재현 없음.
- **즉시 활용**: **NO**(개인) / 조건부(인프라) — 8×H200 전제로 볼트 실행 환경 밖. 참고 가치는 ①MIT 대형 MoE ②하이브리드-리니어(KDA+MLA) 아키텍처 ③SGLang 쿡북의 검증된 1M 구성 3가지.
- **6개월 영향력**: 전작 대비 개선 축(DeepSWE · TB-Science · GDP.pdf)이 **전부 에이전트·문서 처리 축** — [[에이전트축-분기]] 도표의 대형 모델 버전. 대형 MoE도 "아는 것"보다 "찾아오는 것" 개선을 헤드라인으로 쓰기 시작했다는 점이 흐름 관측값.
- **대체 관계**: [[GLM-5.3-Flash]] — AA-Briefcase Elo 비교 축에서 정면(위 인사이트). [[Qwen4-35B-A3B]] 계열과는 규모·활성 구조 축에서 대조.
- **허와 실**: 실 = safetensors·아키텍처 표·배포 문서(SGLang/vLLM)의 구체성. 허 = "자체 비교 7개 중 최고"의 7개가 누구인지 카드 초반부에 미상세(표 후반부 미판독) — OmniDocBench 비교군 목록 ⬜ 미확인.
- **액션**: 카드 후반부 비교표(OmniDocBench 7모델 목록) 확인 — 타사 모델이 몇 개 들어 있는지가 "자사 전작 대비" 비판의 정확한 범위를 정한다.

## 관련 페이지
- [[inclusionAI]] — 조직(Ling 계열 RL/에이전트 모델 기존 수록 + Ming T2I) · [[GLM-5.3-Flash]] — **AA-Briefcase Elo 비교 상대**
- [[에이전트축-분기]] — DeepSWE·TB-Science·GDP.pdf 에이전트 축 수치
- [[latent-MoE]] — 512 전문가·좁은 expert 폭으로 인접(편입 보류, 위 경고)
- [[Nanbeige4.3-3B]] · [[flung-8b]] — 같은 배치 3모델(자기회귀 대형 / OPD 소형 / 비자기회귀 연구)
- [[MiniMax-H3]] · [[Qwen4-35B-A3B]] — 대형/장기 컨텍스트 계열 기존 소스
- [[ai-news]] — 도메인

## 원본
- 출처: https://huggingface.co/inclusionAI/Ling-3.2-flash
- 볼트 HF API 실측(2026-12-13): dl **3,786**(30일) · ♥**302** · MIT · gated False · safetensors 572,572,234,288(≈572.6B) · created 2026-12-07 · lastMod 2026-12-08
- 수집기 대조: dl 3,786 · ♥302 · 572.6B · MIT · 권장 구성(8×141GB / Blackwell 4-GPU) **전부 정확 일치** · **대차 0**
- 확인 범위: 카드 README 앞 7,879자 + 아키텍처 표·SGLang 설정 전문(수집기 부분열람과 동급). 🔴 카드 후반부 비교표(OmniDocBench 7모델 목록) 미판독 · 🔴 미실행
- 신뢰도: ⭐⭐⭐ **medium** — 메타데이터·아키텍처 표 정확 일치, 단 벤치 수치 전부 제작사 측정 + 비교 분모 대부분 자사 전작.

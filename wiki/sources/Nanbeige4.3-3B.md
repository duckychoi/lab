---
title: Nanbeige4.3-3B — SFT와 RL 사이에 OPD를 넣은 3B 에이전트 모델(33B 교사)
type: source
domain: local-llm
tags: [local-llm, ai-news, hf-model, slm, 3b, agentic-llm, on-policy-distillation, looped-transformer, 자체벤치, 에이전트축-분기]
created: 2026-12-13
updated: 2026-12-13
sources: []
reliability: medium
---

# Nanbeige4.3-3B (HF dl 8,899 · ♥1,216)

**HuggingFace**: https://huggingface.co/Nanbeige/Nanbeige4.3-3B · **조직**: [[Nanbeige]] · **GGUF**: Nanbeige4.3-3B-GGUF(dl 89,357)

> [!insight] 핵심 인사이트 — **[[온폴리시-증류]] 가 논문에서 제품 카드로 넘어온 첫 사례이고, 삽입 위치가 새로운 정보다**
> 이 개념의 소스 15건은 전부 **논문**이었다. [[Nanbeige]] 는 3B 학생을 **SFT와 RL 사이**에 OPD 단계를 배치해 [[Nanbeige4.2-3B]] 기반 Looped Transformer 를 만들었고, 교사는 자사 33B([[Nanbeige4.3-33B]])다. 카드 기술로 확인된 OPD 구성 2요소:
> **① 능력 인지 데이터 선별** — 다중 턴 궤적을 어시스턴트 턴 경계에서 잘라 thinking/비-thinking 형식을 혼합(Hybrid-Thinking Mixing)하고, 실패 복구(도구 오류·반복 루프)와 구조적 턴(계획·요약·완수)을 업샘플링. **판정자가 "교사는 잘하고 학생은 못하는" 히스토리만 남기고 교사 참조 응답을 캐싱**한다.
> **② 보상 가중 OPD 목적함수** — 학생이 새 단일 턴 응답을 생성하고, **동결된 33B 교사의 토큰별 역방향-KL 어드밴티지(촘촘 정렬)** + **캐싱된 교사 참조와의 쌍별 판정으로 정규화된 응답 가중**(약한·오류 응답에 집중)의 두 신호를 결합.
> 🎯 카드 서술: *"OPD effectively bridges the cross-scale capability gap **ahead of RL refinement**"* — OPD가 RL의 전처리(격차 축소)로 쓰인다. 이 계보의 소스들은 OPD를 **증류 대체·사후 보정**으로 써 왔는데, **"RL 앞 단계의 초기화"** 배치는 신규 축이다.

## 카드 수치 (전부 자체 측정 · thinking 모드 · 41개 벤치 평균 50.67)

| 벤치 | 4.3-3B | 대조 최고 | 비고 |
|---|---:|---:|---|
| Terminal-Bench 2.1 | **68.57** | 65.17(2위) | ≤4B 전체 1위 |
| Terminal-Bench **4.1** | **12.15** | 1.52 | 🔴 **버전이 바뀌면 68.57→12.15** — 대조군 대부분 0 |
| SWE-bench Pro | **67.85** | 54.30 | |
| Toolathlon-verified | **64.80** | 52.78 | |
| GPQA Diamond | **89.40** | — | |
| BrowseComp | **48.83** | 41.30 | BrowseComp-ZH 54.76 |
| GDPval | 71.37 | **74.50**(15B) | 🔴 15B에 패배 |
| LiveCodeBench v6 | 80.15 | **88.55**(15B) | 🔴 15B에 패배 |

- 표에서 이긴 비교: SparkX2.6-4B 39.25 · MiniCPM5-15B-A2.5B 39.19 · Qwen3.5-9B 30.72 (41개 평균).
- 카드 주장 3단계: *"outperforms every ≤4B baseline across **all 41** benchmarks"* → *"takes the overall lead over substantially larger **9B–15B**"* → 비-thinking 모드가 thinking 켜진 ≤4B 평균을 상회(19개 로컬 업무·리서치 벤치).
- 🔴 **절대값 구분 필수**: "대조군이 0 근처에서 멈추는" 난도 축(TB 4.1 · DeepSWE · OfficeQA-Pro v2)에서 1위의 실제 값은 **12.15** — 상대 승리와 절대 사용 가능은 다르다.

> [!warning] 신뢰도 medium — 전부 제작사 측정
> 41개 벤치 평균 50.67과 개별 수치는 **전부 Nanbeige 자체 측정**이며 독립 재현은 확인하지 않았다. 특히 "41개 전부 ≤4B 상회"는 벤치 선정이 자사에 유리할 수 있는(41개를 볼트가 대조 불가) 전수 주장이다. 15B 패배 2축(GDPval · LiveCodeBench v6)·HMMT·IMO 는 수집기와 카드 표가 일치해 **자기열세 표기를 유지**하고 있다 → [[자기제한-명시]] 정방향 사례.

## 도메인별 추출 (local-llm)

- **실용성 판단**: **로컬 에이전트 모델 후보로 유효.** 3B(비임베딩)/4.17B 총량은 소비자 GPU 영역이고 카드가 *"fast Non-Thinking mode for responsive local workflows"* 를 명시한다. GGUF 공식 배포(Nanbeige4.3-3B-GGUF)로 llama.cpp 경로도 확보돼 있다. 하드웨어 요구·지연시간 수치는 카드에 없다([[파라미터-다중표기]] — "3B"는 비임베딩 기준, safetensors 4,169,800,704 ≈ 4.17B).
- **메모리 아키텍처**: 해당 없음(모델 카드) — 다만 학습 데이터 층에서 판정자(judge)가 교사-학생 격차 히스토리를 선별·캐싱하는 구조가 있다(위 OPD ①).
- **Hermes 적용**: 3B GGUF는 [[hermes-agent]]·[[ollama]] 경로에 바로 얹힐 크기다. 단 에이전트 벤치 수치가 하네스 의존임을 카드도 인정(*"generalizing reliably across diverse agent harnesses"* — 하네스명 미공개) → ⬜ 실측 전 무평가.
- **트레이드오프**: **"찾아오는 것" 이김 vs "아는 것" 짐** — [[에이전트축-분기]] 도표와 정확히 같은 분할. 이김(TB 2.1 · SWE-bench Pro · Toolathlon · BrowseComp)은 전부 도구 실행·검색 축, 짐(GDPval · LiveCodeBench v6 · HMMT · IMO)은 지식·코드 생성 축. 6배치 전의 [[NeoHorse-1-4B]] 표와 같은 방향.
- **오픈소스 구현체**: 가중치 Apache-2.0 · created 2026-12-08(생성 5일 만에 배치 도달) · lastMod 2026-12-11 · gated False.

> [!insight] 🎯 계수기 단서 — **공식 GGUF가 원본의 10.05배** (89,357 vs 8,899)
> 같은 조직([[Nanbeige]])의 공식 GGUF 변환본이 원본을 **10배** 앞선다. [[Black-Forest-Labs]] 의 flux-3-klein-comfy 4.86~5.06배 사례와 **동형** — 단 BFL 케이스는 [[계수기-배수]] 철회(계수 단위 차이)로 반쪽 해소됐는데, 여기는 같은 파일 기준이라 단위 혼동 여지가 낮다. 🔴 **좋아요는 반대**: 원본 ♥1,216(조직 최고) vs GGUF ♥259 — **다운로드는 변환본, 평가는 원본**으로 갈린다. [[원본-파생-역전]] 의 "자사 변형" 하위유형 3호.
> 🎯 같은 조직 내 계보도 이어진다: 4.1-3B(dl 10,933·♥1,063) → 4.2-3B(11,454·♥863) → 4.3-3B(**8,899**·♥**1,216**) — 신모델이 dl 최하위인데 ♥ 최고. 생성 5일짜리 신규의 참여 선행 패턴(72시간 규칙 적용 대상).

## 관련 페이지
- [[Nanbeige4.2-3B]] — 직접 기반 모델(볼트 07-26 수록) · [[Nanbeige]] — 조직
- [[온폴리시-증류]] — **논문→제품 카드 첫 편입** · SFT-RL 사이 배치 신규 축
- [[에이전트축-분기]] — 이김/짐 분할이 개념 도표와 동일 · [[NeoHorse-1-4B]] 같은 배치 전례
- [[파라미터-다중표기]] — "3B"=비임베딩 3B · 총량 4.17B
- [[자기제한-명시]] — 15B 패배 축 표기 유지
- [[임바디드-AI]] — 온디바이스 AI 인접 개념 · [[local-llm]] — 도메인
- 같은 배치: [[Ling-3.2-flash]](대형 MoE — 규모 반대편) · [[flung-8b]](비자기회귀 — 패러다임 대조)

## 원본
- 출처: https://huggingface.co/Nanbeige/Nanbeige4.3-3B
- 볼트 HF API 실측(2026-12-13): dl **8,899**(30일) · ♥**1,216** · Apache-2.0 · gated False · safetensors 4,169,800,704(≈4.17B) · created 2026-12-08 · lastMod 2026-12-11
- 수집기 대조: dl 8,899 · ♥1,216 **정확 일치** · 파라미터·트렌딩 7위·GGUF dl 89,357 일치 · **대차 0**
- 조직(HF API): 모델 23개 · 상위 4.3-3B-GGUF 89,357 · 4.3-33B 12,460(♥1,029) · 4.2-3B 11,454 · 4.1-3B 10,933
- 확인 범위: 카드 README 앞 14,000자 + 주요 표 행 검색(수집기는 2.5만 자 중 앞 7천 자 — 볼트가 OPD 기술부·TB 4.1 행을 추가 확인). 🔴 카드 후반부(41개 표 전체·라이선스 상세) 미판독 · 🔴 미실행
- 신뢰도: ⭐⭐⭐ **medium** — 카드 메타데이터 정확 일치, 단 벤치 수치 전부 자체 측정·독립 재현 없음. 인용 시 "자체벤치" 병기.

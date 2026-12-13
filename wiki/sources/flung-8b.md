---
title: flung-8b — FLUX의 flow 모델을 텍스트로 옮긴 8B 언어 플로우 모델(연구용, CC BY-NC)
type: source
domain: ai-news
tags: [ai-news, hf-model, flow-matching, non-autoregressive, parallel-decoding, research-artifact, 자기제한-명시]
created: 2026-12-13
updated: 2026-12-13
sources: []
reliability: medium
---

# flung-8b (HF dl 5,898 · ♥594)

**HuggingFace**: https://huggingface.co/black-forest-labs/flung-8b · **조직**: [[Black-Forest-Labs]] · **논문**: arXiv 2612.06003 *"Towards Training Your Language Flow Model from Scratch"*(Abdessaied et al., BFL, 2026)

> [!insight] 핵심 인사이트 — **이미지 flow 모델 벤더가 "언어 모델링 첫걸음"으로 온 배치. 오토토큰 방식을 버리고 128토큰 블록을 한 번에 정제한다**
> 카드 첫 문장: *"FLUNG is our **first step into language modeling**. It brings the **flow models behind FLUX** to text."* 토큰을 하나씩 쓰지 않고 **128토큰 블록을 노이즈에서 시작해 병렬 정제**하며, 배치 크기는 샘플러가 정한다 — 기본 64스텝+조기 종료가 **포워드 패스당 4.8토큰**, 32스텝+조기 종료가 **6.5토큰**. 🎯 **32스텝이 "전 64스텝 대모든 벤치에서 2점 이내"** 라고 카드가 명시한다 — 효율 지표가 **토큰/s가 아니라 "패스당 토큰"** 이라는 점이 비자기회귀 계열의 다른 측정 축이다(속도 체감은 런타임·하드웨어에 따라 달라지므로 절대 비교 불가).
> 학습은 오픈 데이터 약 1T 토큰(variational flow matching) 4단계: 사전학습 0.82T → 중간학습 200B → SFT 4.7B → **증류(guidance distillation → flow-map step distillation)** 로 32~64스텝 샘플링 가능. **"단일 GPU에서 구동된다"** 가 카드 서술이다.

## 카드 수치 (논문 기재 · 3시드 평균 · MT-Bench는 GPT-4.1 판정)

64스텝+ES: GSM8K **87.9** · MATH **50.5** · HumanEval **70.7** · MBPP **56.5** · IFEval **76.0** · MT-Bench **5.68** (카드 표에 MBPP+ 열도 존재 — 값은 후반부 미판독)

> [!warning] 🔴 "경쟁 가능"의 분모가 한정돼 있다 — 단, 카드가 스스로 한정했다
> 카드의 비교 표현은 *"competitive with **open-source discrete diffusion models** on math, code"* — **자기회귀 LLM과의 비교는 카드에 없고, 비교 대상 수치도 카드에 없다**(논문 2612.06003에 있다고만 적혀 있음). 즉 "경쟁 가능"은 **비자기회귀 내부 경쟁**이고, LLM 전체에서의 위치는 **카드만으로 판정 불가**다.
> ⚖️ 이 한정을 카드가 **스스로 명시**했다는 점이 이 페이지의 두 번째 요점이다 — 헤드라인을 "LLM과 경쟁"으로 읽으면 [[한정어-탈락]] 이지만, 원문은 분모를 적어뒀다 → [[자기제한-명시]] **정방향 사례**(볼트가 상위 개념의 분모를 뒤집어 읽지 않도록).

> [!warning] 라이선스 — CC BY-NC 4.0, 상용·프로덕션 금지 자인
> *"Released as a **research artifact** … **not intended for commercial use or production deployment**."* — 가중치 공개(DL 5,898)가 권리가 아니다. 실사용 가치는 "로컬 추론 대체"가 아니라 **비자기회귀 텍스트 생성 동향 추적**이다. 학습 데이터 공개 안 함("No training data is …") · 데이터 출처·믹스·라이선스는 논문 부록에 있다고만 표기.

## 도메인별 추출 (ai-news)

- **신뢰도**: ⭐⭐⭐ — dl 5,898 · ♥594 · safetensors 9,032,087,168(≈9.03B = 카드 표기 7.9B+임베딩 1.1B와 합산 일치) 정확 대조. 벤치 수치는 논문 기재(3시드 평균)이며 볼트는 **논문 미열람** — 수치 자체의 재현은 미검증.
- **즉시 활용**: **NO** — CC BY-NC + 상용·프로덕션 금지 + 자기회귀 대비 우위 근거 없음. "단일 GPU 구동"이 실용성 신호처럼 보이지만 카드가 실용 목적을 부정한다.
- **6개월 영향력**: **이 배치의 패러다임 대조군** — 같은 배치 [[Ling-3.2-flash]](560B 자기회귀 MoE)·[[Nanbeige4.3-3B]](OPD로 증류하는 3B)와 나란히, "토큰을 어떻게 뽑는가"의 세 축(자기회귀/병렬 플로우/증류)이 동시 도착. FLUX 뒤의 flow 인프라를 텍스트에 이식하는 경로가 열렸는지를 논문 재현 여부가 갈른다.
- **대체 관계**: [[LTX-2.5]]·[[Multi-Resolution-Flow-Matching]] 같은 flow 계열 소스의 **텍스트 확장**. 이산 디퓨전 LLM([[Ling-3.2-flash]] 와 다른 패밀리)과 경쟁하는 축으로 카드가 스스로 위치 설정.
- **허와 실**: 실 = 128토큰 병렬 정제 + 패스당 토큰 수치 + 조기 종료(4스텝 무변화) 구조 + 단일 GPU 가능성. 허 = "경쟁 가능"의 상대가 자기회귀 LLM이 아니라는 점(수치가 카드에 없어서 직접 대조 불가).
- **액션**: 논문(arXiv 2612.06003) 본문의 비교표 — 자기회귀 대조군이 실제로 있는지, 있다면 어느 등급까지 "경쟁"인지 확보가 이 페이지의 최대 공백. 볼트 arXiv 본문 열람은 이월 규약(초록만 확인).

## 관련 페이지
- [[Black-Forest-Labs]] — 조직 · **이미지 FLUX → 텍스트 확장**(엔티티 갱신)
- [[자기제한-명시]] — 비상업 자인 + "경쟁 가능" 분모 자기 한정(정방향)
- [[Ling-3.2-flash]] · [[Nanbeige4.3-3B]] — 같은 배치 3모델(자기회귀 대형 / OPD 소형 / 비자기회귀 연구)
- [[LTX-2.5]] · [[Multi-Resolution-Flow-Matching]] — flow matching 계열 기존 소스
- [[ai-news]] — 도메인

## 원본
- 출처: https://huggingface.co/black-forest-labs/flung-8b
- 볼트 HF API 실측(2026-12-13): dl **5,898**(30일) · ♥**594** · CC BY-NC 4.0 · gated False · safetensors 9,032,087,168(≈9.03B) · created 2026-12-04 · lastMod 2026-12-04
- 수집기 대조: dl 5,898 · ♥594 · 7.9B(임베딩 포함 9.0B) · CC BY-NC **전부 정확 일치** · **대차 0**
- 확인 범위: 카드 README 앞 9,000자 + 표 헤더 검색(수집기와 부분열람 동급). 🔴 카드 벤치 표 전체 값(MBPP+ 등)·논문 본문·비교표 미판독 · 🔴 미실행
- 신뢰도: ⭐⭐⭐ **medium** — 카드 메타데이터 정확 일치·비교 분모 자기 한정은 신뢰 구조 양호, 단 성능 수치는 논문 기재 미검증 + 상용 불가.

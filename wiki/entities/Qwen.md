---
title: Qwen
type: entity
domain: local-llm
tags: [HuggingFace, 조직, Alibaba, 오픈웨이트, VLM, 파생생태계, apache-2.0]
created: 2026-09-29
updated: 2026-12-16
sources: [Qwen3.8-27B.md, DN-MOPD.md, Ternary-Bonsai-2-27B.md, Qwen4-35B-A3B.md, Grounded-Policy-Learning.md, Qwen-SVG.md, InnovatorVL-v2.md, clef-2.md]
reliability: medium
---

# Qwen

> [!update] 2026-10-04 갱신 — 🔴 **[[Qwen3.8-27B]] 다운로드 집계가 결측 상태다(변화 없음이 아니다)**
> **볼트 실측(2026-10-04T09:12:38Z · expand[] 11필드)**: downloads(30일) **6,895,117** · downloadsAllTime **12,626,437** · likes **16,898** · trendingScore **348** · `safetensors.total` **27,781,427,952**(27.78B) · apache-2.0 · lastModified **2026-08-14** = **51일 동결**.
> 🔴🔴 **두 다운로드 필드가 10-03 볼트 실측과 자릿수까지 동일한데, 같은 응답의 `likes`(+73) · `trendingScore`(−4) 는 움직였다.** ⇒ ⚖️ **레코드 캐시가 아니라 다운로드 집계 파이프라인의 결측이다.** **기대 일증분 23만~29만**(09-30→10-03 누적 +882,222/3일)이 0 과 양립하지 않는다 → [[캐시된-지표-신선도]] 결정적 시험.
> 📌 **수요 구조**(10-03 까지 데이터 기준): 30일 **6,895,117** / 누적 **12,626,437** = **54.61%** — 나이 60일 중 최근 30일에 생애 다운로드 절반 이상이 집중. 🎯 **`lastModified` 51일 동결인데 수요가 유지된다.**
> 🏆 **파생 생태계 — 이 모델이 베이스로서 측정 기준이 됐다.** [[Ternary-Bonsai-2-27B]](prism-ml · `base_model` = `Qwen/Qwen3.8-27B`)가 **FP16 14종 평균 86.32** 를 분모로 *"98.2% 유지"* 를 주장한다. ⇒ 📌 **Qwen3.8-27B 의 FP16 성능이 제3자 양자화 벤더의 기준선으로 쓰이고 있다** — 🔴 **단 그 86.32 는 **prism-ml 이 측정한 Qwen3.8-27B 점수**이고 Qwen 공식 수치가 아니다**([[비매칭-비교]] 주의).
> 🆕 **같은 파생 카드가 Qwen3.8-27B 의 구조를 적는다**: *"**262K-token context** … kept practical by the **Qwen3.8-27B hybrid-attention backbone(~75% linear attention)**"* · 성분 분해 **24.35B 백본(64블록) + 2.54B 임베딩/LM헤드 + 0.46B 비전 타워(27블록)**. ⇒ 🏆 **볼트가 베이스 모델의 내부 구조를 파생 모델 카드에서 얻었다** — ⚖️ **제3자 서술이므로 Qwen 공식 확인 필요**(actionable).
> 🔴 **벤치 표 열 귀속 미해소(이월)** — 카드 표가 열당 최대 5개 수치를 갖고 볼트는 **1열을 이 모델로 가정**한 수집기 값을 그대로 둔 상태다(HLE `30.8 / 24.0 / 34.7 / 22.0 / 40.0` 중 어느 열인지 미확정 ⇒ **40.0·42.9 가 경쟁 모델일 가능성**). 🏆 **오늘 해결 경로가 확인됐다** — [[LTX-2.5]] 에서 **HTML 렌더 페이지가 익명 200** 임을 발견했고 **Qwen3.8-27B 는 게이트도 없다.** ⇒ 📌 **미해소 이유가 "어렵다"가 아니라 "안 했다"로 확정** → actionable 최우선 · [[표-부분인용]].

> [!note] 정체
> [[Qwen3.8-27B]] 등 Qwen 계열 오픈웨이트 모델을 배포하는 **HuggingFace 조직 계정**. 볼트에 **파생본이 먼저 쌓이고 본체는 09-29 에야 처음 배달**된 특이 사례다.

## 볼트가 아는 것

- [[Qwen3.8-27B]] — `Qwen/Qwen3.8-27B` · **DL 6,844,348**(30일 · 볼트 실측 2026-09-29 · 배치 내 1위) · ♥16,521 · **Apache-2.0** · `gated: False` · created 2026-08-05 · **`safetensors.total` 27,781,427,952** · pipeline **`image-text-to-text`**(VLM)
- 볼트 보유 파생본: [[Qwen3.8-27B-FP8]](`Qwen/Qwen3.8-27B-FP8` · 자체 파생) · [[Qwen3.8-27B-GGUF]](`unsloth/...` · 제3자) · [[Ternary-Bonsai-2-27B]](`prism-ml/...` · 제3자 삼진 양자화)
- 연구 사용: 같은 배치 [[DN-MOPD]] 가 **Qwen3.5 계열 3개 크기**로 실험, [[Post-Training-Behavioral-Shadows]] 가 **Qwen2.5-1.5B** 사용

## 🎯 볼트가 주목하는 것

🏆 **이 조직의 실질 영향력은 자기 다운로드가 아니라 파생 생태계다.** 오늘 배치 HF 모델 3건 중 **2건이 Qwen 계열**이다 — 본체([[Qwen3.8-27B]] DL 684만) + 삼진 양자화본([[Ternary-Bonsai-2-27B]] DL 346만, `base_model` 태그로 확인). **합치면 배치 DL 의 압도적 다수.**
🎯 **연구 벤치 백본으로도 기본값이 됐다** — 오늘 논문 5건 중 **2건이 Qwen 을 학생/백본으로** 쓴다. **Apache-2.0 + 가중치 공개가 만든 위치**다([[Lightricks]] 의 `gated`·`other` 와 정반대).

📌 **그러나 [[원본-파생-역전]] 이 볼트 등록 순서에서 일어났다** — 파생본 3종이 먼저 들어오는 동안 **본체 URL 은 생성 후 55일(08-05 → 09-29) 동안 배달되지 않았다** → [[선발창-누락]].

> [!warning] ⬜ 볼트가 확인하지 않은 것
> - **조직 전반(모델 수·Qwen3.5/3.6/3.7 라인·기업 소속)을 조회하지 않았다.** Alibaba 계열로 알려져 있으나 **볼트가 확인한 사실이 아니다** — 미검증 표기 유지.
> - 🔴 [[Qwen3.8-27B]] 모델카드의 벤치 표(OSWorld 84.3 등)는 **전부 벤더 자기보고**이며 볼트 미열람.
> - ✅ **제3자 수치는 1건 있다** — 09-28 [[hindsight]] Retain 리더보드에서 **7위 · 지연 30.7s · 233 tok/s**(DL 1위 모델이 그 과제에선 최하위권) → [[상대속도-가림]].

## 관련 페이지
- [[Qwen3.8-27B]] · [[Qwen3.8-27B-FP8]] · [[Qwen3.8-27B-GGUF]] · [[Ternary-Bonsai-2-27B]] · [[prism-ml]]
- [[DN-MOPD]] · [[Post-Training-Behavioral-Shadows]] · [[hindsight]]
- [[원본-파생-역전]] · [[선발창-누락]] · [[상대속도-가림]] · [[파생저장소-식별]] · [[local-llm]]

## 원본
- 출처: https://huggingface.co/Qwen
- 볼트 실측: HF API `models/Qwen/Qwen3.8-27B` (2026-09-29 09:08 UTC)
- 신뢰도: ⭐⭐⭐ (모델 1건 메타 실검증 · 조직 전반·소속 미조회)

> [!update] 2026-09-30 — [[Qwen3.8-27B]] DL **7,020,239**(트렌딩 내 1위) · 🎯 **47일 정지 상태로 하루 +17.6만**
> 볼트 실측(09-30 09:13): DL30 **7,020,239**(드리프트 0) · allTime **11,744,215**(완전 일치) · ♥**16,590** · apache-2.0 · created 2026-08-05 · **lastModified 2026-08-14(47일 정지)** · `safetensors.total` **27,781,427,952**(완전 일치)
> 🏆 **파생 계보를 API 로 직접 검증**: [[Ternary-Bonsai-2-27B]] 응답에 `base_model: ["Qwen/Qwen3.8-27B"]` · 태그 `base_model:quantized:…` **실측**.
> 🎯 **파생/본체 비율이 고정이다**: 50.5%(09-29: 3,457,124/6,844,348) → **51.0%**(09-30: 3,581,027/7,020,239). 하루 사이 본체 +175,891 · 파생 +123,903 — **함께 움직인다**. → [[원본-파생-역전]] 에 **"역전이 아니라 연동"** 추가.
> 📌 **47일 정지 + 하루 17만 DL** 조합이 [[Omni-IO-Skills]] 의 *"모델 갱신 없이 하네스로 능력 확장"* 과 같은 날 같은 방향을 가리킨다 — **모델은 멈춰도 위층은 움직인다.**
> 🔴 사내 벤치 문제 미해소(SWEBench 79.0 각주 *"In-house"*) — 오늘 [[Omni-IO-Skills]] 의 **UniM-90 출처 미확인**과 같은 계열.

---

## 🔄 2026-10-02 갱신 — **원본보다 파생이 16.9배. 2회 연속 안정이다**

[[Qwen-Image-2.1]] 볼트 실측: DL30 **76,938**(완전 일치) · ♥2,806 · `safetensors.total` **7,115,124,736**(수집기 완전 일치) · `license_name` **`qwen-research`** · 다운로드 랭크 6위

✅ **09-27 볼트 요청 2(파라미터 대조) 이행 완료** — 카드 *"7B parameters in its **visual generation component**"* ↔ API **7,115,124,736**. 🎯 **카드가 범위를 한정해 적은 것이 확인됐다**(텍스트 인코더 `qwen3vl_8b` 별도) → [[한정어-탈락]] **모범 사례**. 📌 **이 한정어를 떼면 VRAM 추정이 절반으로 틀린다.**

🔴 **그러나 유통은 Qwen 레포에서 일어나지 않는다**:
| 레포 | 제공자 | DL | 배수 |
|---|---|---|---|
| [[Qwen-Image-2.1]] | **Qwen** | 76,938 | 1× |
| [[Qwen-Image-2.1-Uncensored-GGUF]] | [[abenzerps]] | **1,303,476** | **16.9×** |
| [[Qwen-Image-2.1-viggle-turbo]] | 제3자 | 217,638 | 2.8× |

🎯 **2차→오늘 증가율이 원본 +81.2% · 파생 +82.1% 로 거의 같다** ⇒ **배수가 수렴하지 않는다. 구조적 격차다** → [[원본-파생-역전]].
📌 **판독: Qwen 의 실제 영향력을 자사 레포 DL 로 세면 크게 과소평가된다.** 베이스 제공자는 **가중치를 공급하고 유통은 재배포자가 한다.**

**카드로 확인된 기능**: 생성·편집 통합 1모델 · 32 Single-Stream DiT 레이어 · 혼합 입도 어텐션 + 프리픽스 KV 캐시 재사용 · 🎯 **RGBA 투명 이미지 네이티브 생성·편집**(후처리 누끼 불필요) · 편집 참조 이미지 **최대 10장**

🔴 **미확인**: 카드 **벤치마크 수치 0개** · `qwen-research` 상업 조건(링크는 있으나 본문 미열람) · 166행 중 90행만 열람

### 관련 페이지 추가
- [[Qwen-Image-2.1]] · [[Qwen-Image-2.1-Uncensored-GGUF]] · [[abenzerps]] — 재배포자
- [[원본-파생-역전]] · [[한정어-탈락]] — 모범 사례 · [[대체필드-대조]] · [[파생저장소-식별]]

---

## 🔄 2026-10-06/10-10 갱신 — 벤치 표 열 귀속이 확정됐다

> [!insight] 🏆🏆🏆 볼트 3배치 연속 미해소(= 자체 Belief Trapping 선언) 항목이 해소됐다
> [[Qwen3.8-27B]] 카드 `<th>` 파싱 결과 **열 순서 확정**: ① **Qwen3.8-27B** ② Qwen3.6-27B ③ Qwen3.7-Plus ④ Muse Glimmer-30B ⑤ Opus4.6 Max
> ⇒ ✅ 10-04 수집기 가정("1열을 이 모델로")은 **옳았다.**
>
> **귀속 확정 후 이 조직 플래그십의 위치**
> - **표 내 1위**: QwenSWEBench 79.0 · OSWorld-Verified 84.3 · LiveCodeBench v6 90.3 · AndroidWorld 81.9 · Terminal Bench 2.1 73.0
> - **밀리는 축**: GPQA Diamond 89.2(**3위**) · HLE 30.8(**3위**) · NL2Repo-Bench 42.3(2위)
> ⇒ ⚖️ **코딩·에이전트는 1위이고 프런티어 지식은 3위다.** "1위 모델"이라 쓰면 틀린다 → [[복합지표-분해]]

> [!warning] 🔴 10-04 추측 1건이 틀렸다 — 표가 평평한 5열 격자가 아니다
> **42.9 는 경쟁 모델 값이 아니라 Qwen3.8-27B 자신의 Agents' Last Exam `Score`** 이고 **같은 칸의 `Pass@1` 이 20.4** 다(40.0 은 Opus4.6 Max 의 HLE 로 추측이 맞았다).
> ⇒ 🆕 **일부 행은 칸마다 2지표를 담는다**(`Pass@1`/`Score` · `Pass@3`/`Average` · `Without CI`/`With CI`) → 📌 **[[표-부분인용]] 규약 추가: 열 귀속을 확정해도 "칸 내부 지표 수"가 남는다.**

> [!insight] With CI 가 별개 축이다
> MathVision **90.0 → 94.6** · BabyVision **65.7 → 85.6(+19.9)** · CharXiv **83.7 → 90.2**.
> ⚖️ **Opus4.6 Max 는 Without CI 만 보고 ⇒ 직접 비교 불가 구간.** → [[비매칭-비교]]
> 📌 카드 각주 *"HLE: Judged by GPT-4o"*(심판 명시) · 하네스 **Claude Code 자인** → [[하네스-설계-축]]

> [!insight] 📌 파생 생태계 — 이번 2배치에 3건
> - [[Ternary-Bonsai-2-27B]]([[prism-ml]]) — 삼진 양자화 · `base_model` Qwen3.8-27B
> - [[Qwen3.8-Flash-Next-GSQ-RCO-GGUF]]([[ISTA-DASLab]]) — `base_model` Qwen3.8-Flash-Next · **`mmproj` 분리 확인**
> - [[Qwen-Image-2.1-Uncensored-GGUF]]([[abenzerps]]) — `Qwen/Qwen-Image-2.1` GGUF · `license: other` ⚠️ **원본 라이선스 관계 미확인**
> ⇒ 📌 **이 조직 모델이 양자화·우회 생태계의 기반이 되는 패턴이 지속된다.**

> [!insight] 외부 측정 — [[Learn2Play]] Table 1
> **Qwen 3.8 Max: Max 72.5 / Mean 51.1** (11종 중 중위권 · 최고 에이전트는 Claude Opus 5.5+OpenCode 80.1/61.0).

## 관련 페이지 (갱신 추가)
- [[Qwen3.8-27B]] · [[표-부분인용]] · [[복합지표-분해]] · [[비매칭-비교]]
- [[Ternary-Bonsai-2-27B]] · [[Qwen3.8-Flash-Next-GSQ-RCO-GGUF]] · [[Qwen-Image-2.1-Uncensored-GGUF]]
- [[Learn2Play]] · [[지표-창길이]] · [[Alibaba]]

- 🔄 **2026-10-15**: [[Qwen3.8-27B]] dl30d **7,221,327** / 전체 **15,329,568** · likes 17,738 · trendingScore **333** · 🏆 **`safetensors.total` 27,781,427,952 — 12자리 3배치 연속 일치**(10-13·10-14·10-15 ⇒ 신뢰 구간 진입 · 수집기 "재확증"=2배치를 볼트가 3배치로 정정) · 🏆 **`createdAt` 2026-08-05 → `lastModified` 2026-08-14 = 생성 후 9일만 수정, 이후 62일 무수정** ⇒ 🆕 **"정체"가 아니라 완성 후 동결** · 🏆 **30일/전체 = 47.1% ⇒ 채택 가속 중** ⇒ 🔴 **10-14 볼트 "2개월 정체인데 2위" 긴장 판정을 금일 수정** · 🏆 **`image-text-to-text` 태그 = 멀티모달 사실 발굴** · 🔴 **`QwenSWEBench` 구성이 거짓이월 정리 중 양쪽 장부에서 삭제됨 → 이월 복원**(5배치)

- 2026-10-24 — [[WeVisOne-VL]] 베이스 = Qwen3-VL(2B/4B) · [[OpenDS-World]] LLM 판정자 = Qwen3.8-27B · OpenDS 정확도 Qwen3.8-Max 25.5% / Qwen3.8-Flash 12.0%(예산 소진 81.5%).

## 🔄 2026-11-01
- [[WorkFactory]] — Qwen3.5-4B · Qwen3.6-27B · Qwen3.6-35B-A3B 파인튜닝(WorkPilot). 🔴 879→1565는 공식값과 로컬 추정의 비교다. [[MLLM-Retrieval-Heads]] — Qwen3-VL-8B 페이지 검색 Micro R@1 +6.03.

## 🔄 2026-11-04
- [[Qwen3.8-27B]] dl30 **8,014,877**(+99,240 · 1일) · 누적 20,960,828 · likes 19,105 · 모델 82일 동결. 🔴 수집기가 IFBench Opus 62.5 · 3.6/3.7-Plus/Glimmer 비교열 · HLE "Judged by GPT-4o" 각주 누락.
- `Qwen/Qwen-Image-2.1-Turbo`(8스텝 · CFG 1 · 7B, 30일 42,908) 가 [[Qwen-Image-2.1-Uncensored-Quantized]](→ 개명 `abenzerps/Qwen-Image-2.1-Turbo-Quantized`)의 새 베이스가 됐다. 🔴 파생 카드의 "베이스가 무검열 네이티브 지원"은 공식 Turbo 카드에 근거 없음(grep 0건).

## 🔄 2026-11-08
- 🆕 [[Qwen3.5-4B-GLB-3D-Coder]] — ccore 의 Qwen3.5-4B 파생 2호(전작 [[Qwen3.5-4B-3D-Coder]] 1주 후) · GLB 내보내기 특화 · 데이터 3,918예 · dl30 24,479(+4,223/1일) · 정량 벤치 0.
- [[Nemotron-3.5-Transcribe-30B-A4B]] 의 비교 대상 Qwen3-ASR-1.7B(Open ASR 4.94 · 다국어 6.49) — 오픈 ASR 차순위로 인용됨.
- [[DPDM]] 의 의미 인코더 = Qwen3.5-27B.

## 🔄 2026-11-14
- 🆕 [[qwen-code]] ★30,134 — 공식 코딩 에이전트 CLI.
- 파생 3건: [[AutoTrust-JEV-27B]](Qwen3.8-27B → 결정 모델) · [[Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF]](Flash-Next 양자화본 텐서 이식) · [[DavidAU-Qwen3.5-9B-Defiant-Fable]](Qwen3.5-9B 무검열 파인튜닝).
- [[Actor-Judge-Teacher]] 의 정책 모델이 Qwen2.5-1.5B.

## 🔄 2026-11-16
- 🆕 [[qwen-concept-27b]] — [[Qwen3.8-27B]] down-proj 9개 학습 없는 재작성 · GPQA +4.3 [CI +1.8, +7.1] · 사고 토큰 −27~54% · **노름 맞춤 랜덤 편집 대조군**은 CI 0 걸침. 측정은 Q8_0.
- 🆕 [[Qwen-Image-2.1-Uncensored-Omni-Quantized]] — chatrlabs · Qwen RESEARCH LICENSE(비상업) · 32k 중간 체크포인트 SFW −4.0 후 90k 회복(볼트 추가) · 양자화본 미측정.
- [[Gamer]] 가 Qwen3.5/Qwen3-VL 기반 게임 VLA(실시간 평균 31.5 vs 범용 17.6).

## 🔄 2026-12-06
- 🆕 [[Qwen4-35B-A3B]] — Qwen4 오픈 시리즈 첫 공개(35B MoE · 활성 3B · 12-03 · Apache-2.0). DeepSWE 61.8로 Qwen3.8-27B(42.2) 대비 +19.6 — 볼트 보유 모델 대비 에이전트 코딩 대폭 상승, local-llm 기본 교체 후보 1순위. 단 GPQA 86.9 < 27B 89.2 · Terminal Bench 4.1 21.2 < Flash-Next 24.2(전방위 우위 아님 — 카드 차트가 지는 항목도 그대로 표시).
- [[원본-파생-역전]] — 비공식 unsloth GGUF dl이 원본의 106.7배(수집 시점 · 현재 116.7배) — 재배포형 등재. 12-03 "dl30 창 지연" 추론이 하루 만에 관측으로 확인(dl30 33,535 → 63,617).
- [[Grounded-Policy-Learning]] — KAIST가 Qwen3.5-9B 기반 CUA를 반사실 학습으로 OSWorld 37.6 → 48.0.

## 🔄 2026-12-07
- **[[Qwen4-35B-A3B]] 역전 추적 3일째(볼트 실측)**: 원본 dl30 **102,783**(하루 +39,166) · unsloth GGUF 11,246,009 = **109.3배**(116.7 → 109.3 — 원본이 더 빨리 늘어 배수 축소). ⚖️ **공식 FP8 판정**: Qwen 조직 자체 Qwen4-35B-A3B-FP8 dl30 **62,978** — 공식 양자화는 별도 소스 불필요, 원본 페이지 병기(Kolibri/MiniCPM5 선례). [[원본-파생-역전]] · [[계수기-배수]] 갱신.

## 🔄 2026-12-12
- 🆕 **[[Qwen-SVG]]** (HF 데일리 12-11 5위 · 업보트 50 · 저자 8명 · 레포 QwenLM/Qwen-SVG ★2,667 — HF API 기재값 미재확인) — 텍스트·이미지·영상·**오디오** 생성을 **하나의 코드 생성 문제**로 통합(CodeLanguage·CodeImage·CodeVideo·CodeAudio — 오디오는 MDCT 계수를 코드에 저장, JS 렌더러 합성). 🟡 **초록에 정량 수치 0개** · 가중치 공개 여부 ⬜. [[Unlimited-SVG]]([[Baidu]])와 같은 축 경쟁작 — **[[코드-중간표현]] 축 5번째 생성물**(조판 텍스트·오디오가 스펙트럼 신규). Qwen 조직의 연구 성향이 "벤치 백본"에서 "생성 표현 실험"으로 분기한 관측.

## 🔄 2026-12-16
- **[[Qwen4-35B-A3B]] 파생 배수 재측정(볼트 HF API)** — 원본 dl30 **331,870** · ♥**10,019** vs unsloth/Qwen4-35B-A3B-GGUF dl30 **31,858,394** · ♥**4,069** = **96.0배**(10시점째 · **100 밑돌음 5연속** — 수집기 자기보고 "약 96배"와 일치 ✓). → [[원본-파생-역전]] 갱신.
- 🆕 **Qwen 백본 2건 동시 도착**(외부 제품이 Qwen을 백본으로 채택): ① [[clef-2]]([[Cloudflare]] · safetensors 합계 56,823,261,843 — **Qwen4-35B-A3B 원본과 바이트 단위 동일**, 백본 표기의 직접 확인) ② [[InnovatorVL-v2]](Qwen3.5-9B-Base 파인튜닝 · 과학 벤치 +17.70 주장 — 단 가중치 미공개). "백본 인프라화"의 양방향: 기업 제품(결정 전용)과 연구 모델(과학 특화)이 같은 날 Qwen 위에 지어졌다.

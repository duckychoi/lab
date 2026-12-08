---
title: NVIDIA
type: entity
domain: local-llm
tags: [ai-news, nvidia, quantization, nvfp4, hardware, inference, harness, agent, entity]
created: 2026-07-04
updated: 2026-12-06
sources: [Qwen3.6-27B-NVFP4.md, LocateAnything-3B.md, SoL-Pi.md, NVIDIA-Nemotron-3.5-Bolt-E4B-4GB.md, Posterior-Matching-Distillation.md, Agentic-Geometric-Perception.md, AnyFlow-2.0.md, USDCraft.md]
reliability: high
---

# NVIDIA

> [!insight] 2026-09-18 추가 — [[SoL-Pi]]: 🔴 **볼트가 수집기 배달에서 소속을 직접 찾아냈다**
> ```
> 볼트 실측 (HF papers API) — raw에 "NVIDIA" 라는 단어가 없었다
>   githubRepo  : NVlabs/SoL-Pi      githubStars : 2,185
>   authors     : 14                 upvotes     : 35
> ```
> 🎯 **이 회사가 토큰을 줄이는 논문을 썼다.** 하네스 계층에서 자동연구 루프를 확장해 **선택압을 통과한 메커니즘 4개**를 남겼고, 51과제 EdgeBench에서 **토큰 44.7~49.0% · API 비용 약 1/3 절감**(정확도는 Pi와 *동등*).
> 🔴 **이해관계와 반대 방향의 주장이다** — 토큰이 줄면 연산 수요가 준다. 그래서 이 수치는 벤더 자기이익 보정이 필요 없는 드문 종류다.
> 🎯 **볼트가 아는 NVIDIA의 자리가 바뀐다**: 기존 2건은 **양자화·하드웨어**([[Qwen3.6-27B-NVFP4]]·[[LocateAnything-3B]]) = *"같은 모델을 내 칩에서 싸게"*. 이번은 **하네스** = *"모델을 안 바꾸고 호출 횟수를 줄인다."* **칩 아래에서 위로 올라왔다.**
> 🔴 기준선이 둘이다 — 네이티브 Codex·Claude Code 대비 시간당 **$8.75~13.50**, **Pi 대비로는 $4.36~5.71**. **절감폭 절반가량은 Pi가 이미 확보한 몫** → [[표-부분인용]] 의 **기준선 축**
> ⚠️ ★2,185는 **조직 후광 미분리**(공개 다음 날 조회) — 채택 증거로 쓰기 전에 누적 곡선 필요
> 📌 [[하네스-설계-축]] 4건 중 **자동탐색 층** 담당. → [[RSI-프레이밍]](*"RSI-inspired"*, 미래형)


> [!insight] 핵심
> GPU·AI 하드웨어·추론 스택(TensorRT-LLM 등) 공급사. 위키 맥락의 주목점은 두 축 — ①**자사 4비트 포맷 NVFP4로 인기 오픈모델을 직접 재양자화·배포**([[Qwen3.6-27B-NVFP4]]·[[Qwen3.6-35B-A3B-NVFP4]]), GGUF 중심 지형에 벤더 네이티브 포맷을 경쟁 축으로 투입. ②**공식 VLM 배포**([[LocateAnything-3B]] HF DL 1.42M로 급증) — visual grounding("어디에 있는가") 수요를 자사 모델로 흡수. 로컬 추론·비전을 자사 하드웨어에 묶는 전략. 앞서 Newton 물리엔진(로봇 훈련 70x)도 이 회사 협업.


> [!insight] 2026-09-10 — [[Qwen3.8-Flash-Next-NVFP4]]: **4비트가 9개 중 5개에서 FP8을 이겼다**
> Alibaba Qwen3.8-Flash-Next를 자사 Model Optimizer로 **NVFP4** 양자화. **9개 벤치 중 5개 상승** — SciCode 16.3→**18.8**(+2.5) · AA-LCR 71.9→**74.1**(+2.2) · MMMU Pro +1.2 · HLE +0.7 · IFBench +0.5. **하락 4개는 전부 1점 미만**(최대 −0.7).
> → **"4비트는 손해"라는 통념이 이 모델에서는 성립하지 않는다.** 트레이드오프가 정확도에서 **하드웨어 세대**(Blackwell 네이티브)로 옮겨갔다.
> **NVIDIA 노선 일관**: 자사 모델이 아닌 오픈 모델을 **직접 양자화해 배포**(third-party 고지 명시). 앞선 Qwen3.6-27B NVFP4 건과 같은 패턴 — **ModelOpt 툴체인의 레시피 증명**이 실제 산출물이다.
> 🎯 **볼트 규칙 적용 대상**: 카드 표는 **FP8 행 전체를 볼드 처리**해 시각적으로 FP8 우위를 암시하지만 **실제 숫자는 절반 이상 NVFP4가 앞선다** → *"자기규정과 자기측정이 어긋나면 측정을 채택"* → [[파생표기-함정]]
> ⚠️ 날짜 불일치(카드 08/31/2026 vs API createdAt 2026-09-02) · 분산·시드 정보 없음(±1점은 측정 분산 범위일 수 있음) · 라이선스 이중 적용(NVIDIA Open Model + Qwen Community 1.0).

## 관련 페이지
- [[Qwen3.8-Flash-Next-NVFP4]] — NVFP4 4비트, 9개 중 5개 FP8 상회 *(2026-09-10 신규)*
- [[Qwen3.6-27B-NVFP4]] — NVFP4 4비트 양자화 배포판
- [[Qwen3.6-35B-A3B-NVFP4]] — 35B NVFP4 배포판
- [[LocateAnything-3B]] — NVIDIA 공식 visual grounding VLM
- [[Qwen3.6-27B-GGUF]]
- [[local-llm]]
- [[vllm]]

## 원본
- 대표 배포: https://huggingface.co/nvidia/Qwen3.6-27B-NVFP4
- 신뢰도: ⭐⭐⭐⭐⭐ (AI 하드웨어·추론 인프라 표준)

> [!update] 2026-09-30 — **[[OpenShell]] 배달(볼트 첫 등장)** · 오늘 배치 **유일한 1차 벤더 소스**
> `NVIDIA/OpenShell` — ⭐**11,043**(볼트 실측 09-30 09:13 · 수집기 11,033 대비 +10) · fork **1,456** · issues **496** · **Apache-2.0** · **Rust** · created **2026-02-24** · 당일 푸시 · 당일 +990(**+9.8%/일**)
> 🎯 **성격**: *"safe, private runtime for autonomous AI agents"* — 자율 에이전트 셸 실행의 **격리·감사 런타임**. [[하네스-설계-축]] 에 **"격리" 층**을 추가했다.
> 🎯 **오늘 GitHub 5건 중 언어·출처가 유일하다** — Python 3 · TypeScript 1 · **Rust 1(본건)**, 그리고 **스타트업/개인 4 · 벤더 1(본건)**.
> 🔴 *"safe, private"* 에 **위협모델이 없다** — 반증 불가 문장이며, **벤더 이름이 검증 요구를 약화시킨다**는 점에서 위험이 더 크다. ⬜ README 미열람.

---

## 🔄 2026-10-02 갱신 — **같은 날 두 소스. 그리고 문서 성실성이 정반대였다**

| 소스 | 축 | 문서 품질 |
|---|---|---|
| [[OpenShell]] | 격리 런타임(Rust · Apache-2.0 · ★14,185) | 🔴 **위협모델 0 · 오버헤드 수치 0** |
| [[Nemotron-3-Diarization]] | 화자분할 모델(99M · `openmdw-1.1` · DL 40,936) | ✅ **DER 수치 9개 + 평가 프로토콜 자기 변호** |

🏆 **같은 벤더가 같은 날 문서 성실성의 양 극단을 보였다.**

> [!warning] 🔴 [[OpenShell]] — 3배치 이월 판정 완료: README 에 위협모델이 없다
> 볼트가 README 전문(93행 · 8,050B)을 열었다. **`threat|attack|adversar|escape|trust boundary` 전수 검색 결과 0개.** 섹션 9개 중 위협모델 섹션 없음. 벤치마크·오버헤드 수치도 0개.
> 📌 **보안 제품에서 가장 묻게 되는 두 가지(무엇으로부터 막나 · 얼마나 느려지나)가 둘 다 1차 진입 문서에 없다.**
> 🟡 **범위 한정**: README 가 외부 독스(`docs.nvidia.com/openshell/…/architecture`)를 지목한다 ⇒ 판정은 *"제품에 위협모델이 없다"* 가 아니라 *"README 에 없고 별도 문서로 밀려 있다"* 다. 🔴 **독스 미열람.**

> [!insight] ✅ [[Nemotron-3-Diarization]] — 모델카드가 자기 채점표를 변호했다
> 참조 라벨 교체 이유(원 주석이 **참조 화자 활동을 과대추정**)를 적고, **다른 참조 라벨로 얻은 결과는 직접 비교 불가**임을 명시하고 **참조 RTTM 링크까지** 제공 → [[측정도구-먼저-반증]] 벤더 자발적 실행.
> 🎯 **DER 수치 9개 완비** · 지연 **0.32s~30.4s 전구간 단일 체크포인트** · 학습 자원(**8노드 × 8×A100-80GB** · 실제 10,000h + 시뮬 82,611h) 공개.

🎯 **볼트 판독**: NVIDIA 라는 이름이 **문서 품질의 보증이 아니다.** 📌 09-30 에 적은 *"신뢰도 높은 출처일수록 검증 요구가 약해진다"* 가 **같은 벤더 내부의 분산**으로 뒷받침됐다 — 벤더 단위로 신뢰도를 매기면 틀린다. **소스 단위로 매겨야 한다.**

⚠️ **형제 모델 주의**: [[Nemotron-3-Nano-Omni]](30B 옴니)와 [[Nemotron-3-Diarization]](99M 화자분할)은 **약 300배 차이의 다른 모델**이다 → [[동일대상-분리오판]] 거짓 병합 금지.

### 관련 페이지 추가
- [[OpenShell]] · [[Nemotron-3-Diarization]] · [[Nemotron-3-Nano-Omni]]
- [[측정도구-먼저-반증]] · [[자기제한-명시]] · [[에이전트-스킬]] — `npx skills add NVIDIA/OpenShell`

## 🔄 2026-11-07
- 🆕 [[auto-ontology]] — 데이터 위 온톨로지 계층(Discover→Ground→Validate→Expose→Learn) · ★9,479(하루 +1,430) · 기본 추론 NIM(`nemotron-3.5-lightning-30b-a3b`) · 🔴 정확도 수치 0건(평가 레포 `auto-ontology-eval` 결과 미게시) · 외부 기여 닫힘.
- 🆕 [[VFlash]] — 궤적·박스 프리미티브 단위 디코딩 · "약 25배"는 H100·배치1 · 🔴 그 표(PointMotionBench)에서 HOT3D ADE 0.122 > 타깃 AR 0.109 · 코드 미공개.
- 수집기 참고(미수록): `nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B` — 화자 인코더로 [[Nemotron-3-Diarization]] 사용(수집기 보고 · 볼트 미대조).

## 🔄 2026-11-08
- 🆕 [[Nemotron-3.5-Transcribe-30B-A4B]] — 11-07 "수집기 참고(미수록)" → **정식 수록**. 화자 인코더 = [[Nemotron-3-Diarization]] **카드 링크로 볼트 확인**(11-07 미대조 해소). 1시간 오디오 · 40개 언어 · Open ASR WER 4.71 · H100 80GB · OpenMDW-1.1 · dl30 63,798.

## 🔄 2026-11-14
- 🆕 [[TTB]](NVlabs/DVSM ★35 · arXiv 2611.17331) — 교차 시점 어텐션을 경량 MLP 에 구워 디코더 전용 시점 합성 최대 23배 가속 · 품질은 SOTA 동급(초록). 굽는 비용 미기재.

## 🔄 2026-11-16
- 🆕 [[SkillEvaluator]] — ★2,083 · 스킬 3단계 평가(검증 · 중복 · 有/無 라이브 비교) · [[SkillSpector]] 와 같은 Verified Skills 파이프라인 · 정적 점수 86.2 는 *INCOMPLETE* 증거.
- [[openworker]] 가 [[OpenShell]] 컨테이너를 샌드박스로 채택(수집기 판독) — NVIDIA 에이전트 보안 구성요소의 외부 채택 1건.

## 🔄 2026-11-22
- 🆕 [[NVIDIA-Nemotron-3.5-Bolt-E4B-4GB]] — Gemma-4-E4B 후학습 SLM 의 Q4_K_M(dl30 195,916). **Q4_K_M 열을 따로 내고 Qwen3.5-4B 에 지는 8행을 공개** — 역할 · 지시 준수 강, 장문맥 · 도구 호출 약. 하네스는 자체 NeMo Gym.
- 🆕 [[Posterior-Matching-Distillation]] — HF 조직 `nvidia`(수집기 미기재, 볼트 확인) · 보조 score 네트워크 없는 확산 증류 · 4스텝 FID 최고 주장(값은 초록에 없음).

## 🔄 2026-12-05
- 🆕 [[Agentic-Geometric-Perception]] (arXiv 2612.06322 · 업보트 40 · 12-03 게재) — 코딩 에이전트가 3D 비전 모델 12종(VGGT-Ω · MoGe-3 · CoTracker3 · SAM 3 · FoundationStereo 등)을 **샘플별 프로그램으로 조합**해 12과제 풀이 · 16설정 중 15개 최강 기존법 상회. 🏆 유일 패배(HAMMER 깊이 68.6 < 71.4)를 표 1에 **빨간색으로 명시** — NVIDIA 소속 논문이 자기 패배를 색으로 표기한 첫 사례. ⚖️ **코드·모델 미공개** — 연구 출하 패턴이 기관별로 갈린다(공개: Nemotron 계열 / 비공개: 에이전트 계열). 샘플당 최대 43분 — 실시간 불가, 오프라인 라벨링용.

## 🔄 2026-12-06
- 🆕 [[AnyFlow-2.0]] (arXiv 2612.05524 · 업보트 45 · 12-03 게재) — 데이터 없는 확산 증류 DTR(궤적+분포 지도를 같은 학생 중간 상태에 동시 적용). VBench 85.02(data-free 최고 · 데이터 사용 AnyFlow 1 85.06에는 소폭 짐) · 다양성 V-JEPA2 L2 25.41 vs 22.55 회복. 초록의 "state-of-the-art **data-free**" 한정어가 표와 정확히 일치 — [[한정어-탈락]] 회피 사례 확정. 코드 미공개([[선언된-구현체-공백]]).
- 🆕 [[USDCraft]] v2 (arXiv 2612.03411 · 업보트 41 · 12-02 게재) — NVlabs · 부품별 물리 타입(강체/로드/셸/볼륨) 프로그램으로 시뮬용 변형체 생성. Action SR 90.0%(원작 17.7%) · 물체당 7.6분/$0.92 · 실로봇 전이 시뮬→실물 −15pp 내외를 표에 공개. 수정 누적 3모듈 하네스 = [[에이전트-메모리-레이어]]의 도메인 지식-누적 변형. 코드 NVlabs/USDCraft ★106.
- NVIDIA 소속 소스가 한 배치에 2건 — 영상 생성 증류(연구)와 로봇 에셋 생성(제품 인접) 동시 진출.

## 🔄 2026-12-08
- 🆕 [[Nemotron-Labs-Image-30B-A3B]] (12-08 · dl30 4,610 · ♥629 — 볼트 HF API 실측 정확 일치 · 생성 09-24 · 수정 12-01 · NVIDIA 자체 라이선스 "other") — LLM(Nemotron 3 Nano) 기반 자기회귀 이미지 생성(30B 중 3B 활성 · 이산 시각 토큰 + 동봉 토크나이저 642M · 코드북 196,560). 🏆 **"Pixel as Code"** — 상위 프레임워크 Nemotron-Labs-VisualCreation이 이미지·웹페이지·프레젠테이션·문서·차트를 **코드로 생성**하고 렌더 결과를 보고 수리 → [[코드-중간표현]] 축. ⚖️ 벤치는 하네스(후보 생성 + Super-VL 선별) 포함 "설정별 최고점" — 모델 단독 점수 아님 · 열세 벤치(GenEval2 65.43 vs GPT Image 2 81.00 · Qwen-Image-Bench 52.46 vs 65.23)도 병기([[자기제한-명시]] 성격). ⚠️ 추론 H100 80GB 4장 + vLLM + CUDA 13 전제 — 개인 PC 구동 대상 아님. 구조화 코드 모델 VisionCode "법무 검토 후 공개" 미공개([[선언된-구현체-공백]]). 📌 NVIDIA 배포 패턴 관찰: 에이전트 계열 미공개(AnyFlow 2.0 · Agentic-Geometric-Perception)인 가운데 **모델 가중치·토크나이저 공개 + 코드 미공개**의 새 조합 — "공개는 가중치까지, 차별화는 하네스" 전략.

---
title: Black Forest Labs (BFL) — FLUX 이미지 생성 모델 개발사 (텍스트 flow 모델로 확장)
type: entity
domain: video-saas
tags: [entity, company, image-generation, flux, bfl, 게이트배포, flow-matching]
created: 2026-10-17
updated: 2026-12-13
sources: [flux-3-image-klein.md, flux-3-image-klein-comfy.md, flung-8b.md]
reliability: medium
---

# Black Forest Labs (BFL)

**HF 조직**: https://huggingface.co/black-forest-labs
**분류**: 이미지 생성 모델 개발사 (FLUX 계열)
**신뢰도**: ⭐⭐

> [!insight] 핵심 — **API 서비스와 가중치 공개를 동시에 하고, 그 경계를 레포 분리로 그었다**
> 금일 확인된 배포 구조:
>
> | 레포 | 성격 | 다운로드(10-17 실측) |
> |---|---|--:|
> | [[flux-3-image-klein]] | **distilled 원본** — *"BFL API 가 실제로 돌리는 바로 그 체크포인트"* | **46,123** |
> | [[flux-3-image-klein-comfy]] | **ComfyUI 재패키징** | **224,108** |
> | (별도 Base 레포) | 파인튜닝·LoRA 용 | 미확인 |
>
> ⇒ 🎯 **distilled = 추론 전용 / Base = 학습용** 으로 선을 그었다. **"서비스와 같은 체크포인트"를 공개한다는 주장이 이 회사 배포 전략의 핵심 소구점**이다.

## 🔴 금일 관측 — 자사 원본이 재패키징에 4.86배 밀린다

**224,108 / 46,123 = 4.86배.** 수집기 측정 시점에는 3.24배였고 **격차가 벌어지는 방향**이다.
⇒ ⚖️ **BFL 이 만든 원본보다 제3포맷 변환본이 더 많이 당겨간다** — 단 **두 레포 모두 `black-forest-labs` 조직 소유**이므로 **자사가 자사 포맷 변환본을 함께 배포하고 그쪽이 이긴 것**이다.
⇒ 🏆 **함의: 모델사의 유통 전략에서 "포맷 어댑터"가 가중치만큼 중요하다.** → [[계수기-배수]] 🔴 **2026-10-24 철회**: 4.86배는 수요가 아니라 계수 단위 차이(single-file 파일당 1회 vs diffusers 1인 1회)였다 → [[계수기-배수]]

## 제품 (금일 확인분)

**FLUX 3 Klein** — t2i + 이미지 편집
- 이미지 트랜스포머 **5.55B** 실측(`safetensors.total` = 5,548,681,984 · 카드 *"5.6B"* 주장 **검증 통과**)
- 텍스트 인코더 **Qwen3-VL-4B-Instruct 별도** ⇒ 🔴 **자사 인코더가 아니라 Qwen 계열을 쓴다**(의존 관계)
- **참조 이미지 최대 10장 → 1장 반환**
- distilled **16스텝(guidance 없음)** / base **50스텝(guidance 3.5)**
- 양자화 **BF16 / FP8 / int8 / NVFP4**
- ⚠️ 카드 명시: ***"Do not use the model without a prompt upsampler"***

## 🔴 배포 관행 — 게이트 레포

- 두 레포 모두 `gated: auto` ⇒ **조건 동의 필요** · `raw/main/README.md` **HTTP 401**
- 라이선스 `other` 🔴 **상업 사용 가능 여부 미확인**
- 🔴 **벤치마크 수치 0건** — 품질 우위를 수치로 주장하지 않는다 ⇒ 경쟁 비교 불가, **자체 A/B 가 도입 전제**

> [!warning] ⚖️ 게이트의 성격 미확인 — [[LTX-2.5]] 선례 적용 필요
> 2026-10-04 에 볼트는 [[LTX-2.5]] 의 게이트가 `extra_gated_description` 상 *"consent to receive **targeted and personalized advertisements**"* ⇒ **안전 게이트가 아니라 리드 수집 게이트**임을 확정했다.
> 🔴 **BFL 게이트의 동의 조건 전문은 미확인이다** — 같은 유형일 수 있다. **다음 배치 확인 대상.**

> [!question] 미해결
> ① 게이트 동의 조건 전문 미열람 ② 라이선스 `other` 상업 조항 미확인 ③ Base 레포 미확인 ④ FLUX 1/2 세대와의 관계·볼트 보유 이력 미대조 ⑤ 회사 소재·규모·투자 등 기업 정보 **전무**(HF 조직 페이지만 봤다)

## 관련 페이지
- [[flux-3-image-klein]] · [[flux-3-image-klein-comfy]]
- [[Lightricks]] ← 같은 생성모델 배포사 · [[LTX-2.5]] 게이트 선례
- [[Qwen]] ← 텍스트 인코더 의존
- [[계수기-배수]] · [[스타-근거-비동행]]

- 🔄 **2026-10-24**: [[flux-3-image-klein-comfy]] **534,837** dl / [[flux-3-image-klein]] **105,768** / 🆕 klein-base **106,650** / klein-pup **43,391** (10-24T09:06Z 실측) · 라이선스 **`flux-kommunity-license`**(비상업 + Qualifying User 상업 출력 예외 · 정의 미확인) · 🔴 comfy:원본 5.06배는 계수 단위 차이(diffusion-single-file vs diffusers) → [[계수기-배수]] · 미해결 ③ "Base 레포 미확인" **해소**

- 🔄 **2026-11-04**: [[flux-3-image-klein-comfy]] **1,032,077**(11-01 대비 +11.5% · 일평균 2구간 연속 감소) / [[flux-3-image-klein]] 159,405 / klein-base 120,013 / klein-pup 63,992 · 4레포 `lastModified` 11-02T23:49Z 일괄 갱신(내용은 게이트로 미확인) · 라이선스 Qualifying User = **연매출 US$5M 미만(계열사 포함)** 카드 문장 확인 → 10-24 미해결 해소

> [!update] 🔄 **2026-12-13 — 분류 갱신: 이미지 생성 모델 개발사 → 텍스트 flow 모델로 축 확장([[flung-8b]])**
> [[flung-8b]](dl 5,898 · ♥594 · **CC BY-NC 4.0** · created 12-04) — 카드 첫 문장 *"our **first step into language modeling**. It brings the flow models behind FLUX to text."* **FLUX의 flow 인프라를 텍스트에 이식**하는 공식 선언. 128토큰 블록 병렬 정제 · 패스당 4.8~6.5토큰 · 논문 arXiv 2612.06003(Abdessaied et al., BFL, 2026).
> ⚖️ **배포 정책이 FLUX와 정반대**: FLUX 계열은 gated auto + 상용 조건부(Qualifying User)였으나, flung은 **비게이트(gated False) + CC BY-NC 상용 금지** — "연구 아티팩트"로 명시. 이미지(상용 제품)와 텍스트(연구 실험)에서 **게이트·라이선스 전략을 분리**한다. ⬜ 향후 텍스트 쪽 상용 등급 모델 여부 미확인.

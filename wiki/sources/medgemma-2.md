---
title: "medgemma-2 — Google 의료 특화 Gemma 4 2종(E4B ~8B · MoE 26B/활성 4B 추정) 동시 공개 — Health AI Developer Foundations 게이트(auto), 카드 본문 미판독"
type: source
domain: local-llm
tags: [local-llm, gemma, gemma-4, medgemma, medical, healthcare, moe, multimodal, gated-model, google, health-ai-developer-foundations, self-limiting]
created: 2026-12-14
updated: 2026-12-14
sources: [https://huggingface.co/google/medgemma-2-E4B-it, https://huggingface.co/google/medgemma-2-26B-A4B-it]
reliability: medium
---

# medgemma-2 — google/medgemma-2-E4B-it · google/medgemma-2-26B-A4B-it (⚠️ 2종 1페이지 병합 — 12-12 cohere-transcribe nano 병합 승인 선례 적용 · 수집기 카드 2건(12-14 자동수집 HF모델 2번·3번)을 variants로 병기)

**URL**: https://huggingface.co/google/medgemma-2-E4B-it · https://huggingface.co/google/medgemma-2-26B-A4B-it
**지표** (볼트 HF API 실측 2026-12-14 · 수집기 값과 정확 일치 · 대차 0 — 단 26B ♥는 아래 대차 +1 기록):
- **E4B-it**: dl30 **13,744** · ♥840 · trendingScore 141(수집기) · lic **other**(Health AI Developer Foundations — 비표준) · **gated: auto** · any-to-any · 생성 2026-12-01 · 수정 2026-12-03 · safetensors **7,996,156,490**(BF16 전량 — 약 8B) · Gemma4ForConditionalGeneration · arXiv 태그 19개(2604.05081·2405.03162·2601.13918 등)
- **26B-A4B-it**: dl30 **12,527** · ♥**925**(볼트·수집기 12-14 실측 924 대비 +1 — 실측 시점 차이의 자연 증가로 추정) · trendingScore 125(수집기) · 동일 라이선스·게이트(auto)·생성일(2026-12-01) · image-text-to-text · safetensors **25,805,936,206**(BF16 전량 — 총 25.8B) · Gemma4ForConditionalGeneration

## 핵심 인사이트
> [!insight] **"의료 특화 파인튜닝이 소형(~8B)과 MoE 대형(26B/활성 4B 추정) 쌍으로 동시 공개 — 의료 도메인에도 '크기 래더'가 갖춰졌다"**
> Google이 Gemma 4 계열을 의료 도메인으로 파인튜닝한 2종을 같은 날(생성 2026-12-01) 공개. **E4B-it**는 약 8B(실측 7,996,156,490 파라미터 BF16) 소형 instruct — pipeline 태그 **any-to-any**(이미지·텍스트 입력), 온디바이스/로컬 의료 보조 후보 크기. **26B-A4B-it**는 총 25.8B의 **MoE 대형판** — "A4B" 명칭상 활성 파라미터 약 4B 추정이지만 **카드 미판독 상태라 활성 수치는 미확정**(이름상 추정), pipeline은 image-text-to-text. 🏆 구조적 함의: [[cellgemma-e4b]](Gemma 4 E4B 기반 세포 단위 모델, 12-07 수록)에서 시작된 "Gemma 4 베이스 + 도메인 특화" 흐름이 **임상 의료 축**으로도 확장 — 같은 베이스 아키텍처를 세포(생물학 연구)·의료(임상 텍스트·영상)로 갈라 파는 도메인 래더. 벤치 수치는 **카드 원문 미판독 상태라 미확인 — 지어내지 않는다**.

> [!warning] 라이선스가 비표준 게이트형 + **카드 본문 미판독(볼트 비로그인) — 의료 제한 문구 전부 미확인**
> 라이선스가 **Health AI Developer Foundations**(표준 오픈 라이선스가 아닌 약관 동의형)이고 게이트가 **auto** — 가중치 접근에 동의 절차가 필요하다. ⚠️ **카드 원문 미판독**: 2026-12-14 볼트 비로그인 `raw/main/README.md` 접근 시도(E4B·26B 둘 다) → **401** — 의료 사용 제한·면책 조항, "의료 조언용 아님" 류의 표준 문구, 벤치 표 전부 **인용·확인 불가** 상태이며 12-13 볼트의 HTTP 200 관측은 **인증 상태에서의 관측으로 추정**(모델 메타데이터 API 엔드포인트는 비로그인에도 공개 — 본 페이지의 수치 전부 API 실측). 수집기는 12-14에도 비로그인 401. 게이트 경위 기록: **12-12까지 수집기 카드 401로 보류 → 12-13 볼트 HTTP 200 확인(게이트 해제) → "다음 배치 HF모델 후보 1순위" 지정 → 12-14 수집·처리 = 볼트 판정→수집 이행 사이클**([[Decepticon]]에 이은 2번째 완주).

## 도메인별 추출 (local-llm)
- **실용성 판단**: E4B ~8B는 **로컬/온디바이스 의료 보조의 현실적 후보 크기**(BF16 기준 약 16GB이지만 양자화 여지는 카드·GGUF 배포 상태 미판독이라 미확인). 26B-A4B는 활성 4B MoE라 로컬 가능성이 이론상 있으나 **VRAM 요구량 미확인** — 총 25.8B BF16 전량 로드가 필요한지 MoE 오프로딩이 가능한지도 카드·커뮤니티 배포 상태 미판독 상태. 의료 도메인이라 검증 비용(오답 리스크)이 일반 모델보다 높다 — 실배포 판단은 카드 판독 후로 보류.
- **Hermes(ChinameBot) 적용**: **NO — 일반 용도 부적합**. 의료 특화 파인튜닝 모델이며 라이선스도 Health AI Developer Foundations(약관 동의형) — 범용 챗봇·에이전트 워크플로우에 탑재하는 축이 아니다. 참고용 관찰: 일반 Gemma 4와 동일한 canonical chat template(Gemma4ForConditionalGeneration · 도구 호출 루프 수정판)를 공유 — 구조 이식성은 있으나 용도 적합성은 별개.
- **트레이드오프**: 일반 벤치 대비 의료 특화 손실 여부 **미판독**(카드의 벤치 표·비교 데이터 확인 불가) — "의료에서 강하다"는 공개 사실이고 일반 능력 유지 정도는 미확인. E4B·26B-A4B 간에도 벤치 비교 미판독. 라이선스 약관이 표준 Apache/MIT류와 달라 재배포·파인튜닝 조건 확인이 선행되어야 한다(약관 원문 미판독).
- **오픈소스 구현체**: 가중치는 safetensors로 공개(BF16 전량 — API 실측) · 라이선스 other(Health AI Developer Foundations) · **게이트 auto** — HF 계정 동의 절차를 통과해야 다운로드 가능. 볼트 비로그인 상태로는 카드·가중치 모두 401. GGUF 등 양자화 파생 배포 여부 미확인.

## 관련 페이지
- [[Google]] — 제작 조직(Gemma 4 계열 전체 공급자)
- [[cellgemma-e4b]] — 12-07 수록 · 같은 Gemma 4 E4B 베이스의 세포 단위(생물학) 특화 모델 — "베이스 공유 + 도메인 갈라치기" 대조 축
- [[LingSante-3.1-flash]] — 같은 배치 의료 대형 MoE — 크기·특화 대조 축(포크 B 생성 중 · 2026-12-14 기준 파일 미존재)
- [[Gemma-4-E4B]] — 공통 베이스 계열(볼트 보유 소스) · 이전 세대 [[medgemma]] 계열 페이지는 볼트에 없음(2026-12-14 `grep -i medgemma` 전볼트 확인 — medgemma-2가 최초 수록)
- [[계수기-배수]] — dl 1.3만 · ♥800+대의 관심 구조 — 의료 모델이 "다운로드 대비 좋아요 밀도"가 높은 축(♥/dl ≈ 0.061~0.074)
- [[Decepticon]] — 볼트 판정→수집 이행 사이클 1호(이 페이지는 2호)
- [[local-llm]] — 소속 도메인

## 원본
- 출처: https://huggingface.co/google/medgemma-2-E4B-it · https://huggingface.co/google/medgemma-2-26B-A4B-it
- 검증: 볼트 HF API 실측 2026-12-14 — E4B **dl30 13,744 · ♥840 · 생성 2026-12-01T10:29 · 수정 2026-12-03 · license:other · gated:auto · any-to-any · safetensors 7,996,156,490(BF16)** / 26B-A4B **dl30 12,527 · ♥925(수집기·볼트 12-14 924 대비 +1 — 대차 +1 기록) · 동일 라이선스·게이트·생성일 · image-text-to-text · safetensors 25,805,936,206(BF16)** — 양쪽 모두 dl30·생성·수정·라이선스·게이트·파라미터는 수집기 값 정확 일치. **카드 raw 접근 시도(2026-12-14, 비로그인): E4B·26B 모두 HTTP 401 — 카드 미판독(볼트 비로그인) · 12-13 볼트 200 관측은 인증 상태로 추정**
- 신뢰도: ⭐⭐ (Google 공식 모델 · 지표·메타·파라미터는 API 직접 실측으로 신뢰 가능 · 단 **카드 본문·벤치·용도 제한 문구는 미판독** · dl 13,744/12,527 · ♥840/925)
- 한계: 벤치 수치·의료 사용 제한 문구·면책 조항·활성 파라미터(26B-A4B의 "A4B" 해석)·VRAM 요구량·GGUF 파생 여부 전부 **카드 판독이 선행되어야 하는 미확인 항목** — 인용 시 "API 메타 실측 + 카드 미판독"을 명시하고 벤치·제한 문구를 지어내지 말 것. 게이트 해제 후 볼트 인증 상태에서 카드 재판독 필요.

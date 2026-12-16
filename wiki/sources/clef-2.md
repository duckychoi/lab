---
title: "clef-2 — 텍스트 생성 없이 '결정'만 내는 멀티모달 분류 모델(Cloudflare · Qwen4-35B-A3B 백본)"
type: source
domain: ai-news
tags: [ai-news, hf-model, classification, decision-model, cloudflare, qwen-backbone, routing, low-latency]
created: 2026-12-16
updated: 2026-12-16
sources: [https://huggingface.co/Cloudflare/clef-2]
reliability: high
---

**모델**: Cloudflare/clef-2 · dl30 **2,170**(볼트 HF API 재확인 · ♥**424**) · image-text-to-text · Apache-2.0 · 생성 2026-12-08 · 백본 Qwen4-35B-A3B · safetensors 합계 **56,823,261,843(≈56.8B)** — **[[Qwen4-35B-A3B]] 원본과 바이트 단위 동일(백본 주장의 직접 확인)** · 볼트 수록 판정: **승인**(아래)

## 핵심 인사이트
> [!insight] "생성 모델에게 분류를 시키는 관행"을 뒤집는 인터페이스 — 텍스트를 뱉지 않고 forward 1회에 선택지 확률을 반환한다
> 상태(텍스트·JSON·이미지·영상)와 타입 지정 질문 스키마(**choice/score/noul=참거짓**)를 넣으면 **1회 forward로 각 선택지 확률 반환** — 출력 파싱 불필요. 구조: Qwen4-35B-A3B 백본(비전 인코더 포함) + **질문 공동 채점 트랜스포머 헤드**. 카드 내부 벤치(Decision Index): BFCL 99.4, BANKING77 96.0, MMLU-Pro 91.0(전작 Clef 66.0), GPQA Diamond 71.9, 보안 인시던트 워크플로 정확도 71.7(Baseten Bison 1 49.2) — 반면 **SGD 44.7 · ACOS 30.4 · ANLI 70.1 등은 경쟁 모델에 크게 뒤짐**([[자기제한-명시]] 이긴/진 표 동시 게재). SGLang 지원 예정.

> [!note] 볼트 수록 판정 — **승인**(12-16)
> 수집기의 파생 제외 규칙 대상(Qwen4 파인튜닝 파생)과 다르다: GGUF 등 **무변형 재배포**가 제외 대상이고, clef-2는 **별도 헤드·독자 인터페이스·독자 벤치 체계를 갖춘 아키텍처 확장 제품** — [[InnovatorVL-v2]]와 같은 "백본 + 독자 설계" 원본 취지. 단, "원본 모델"은 아니므로 백본 의존 관계를 페이지 전체에 명시. safetensors 합계가 Qwen4-35B-A3B 원본과 정확히 일치하는 것으로 백본 구성이 직접 확인됨.

## 도메인별 추출 (ai-news 템플릿)
- **신뢰도**: dl30 2,170 · ♥424 · Apache-2.0 · safetensors API 실측(백본 바이트 일치) · 지는 벤치 행 동시 공개 → high(내부 벤치 한계는 유지).
- **즉시 활용**: 조건부 YES — 라우팅·티켓 분류·모더레이션처럼 **정해진 선택지 판단을 대량·저지연**으로 돌리는 워크로드. 생성 파이프라인의 "분류 스텝"을 이 모델로 치환하는 실험 후보.
- **6개월 영향**: 모델 역할이 "텍스트 생성"과 "결정"으로 분해되는 흐름의 대표 — 12-16 배치 축("한 모델이 다 하지 않는다")의 모델 측 표본. 생성 모델이 분류까지 하던 시절의 출력 파싱 실패·지연·비용을 구조적으로 제거.
- **대체 관계**: 생성형 LLM의 few-shot 분류, 전통 분류기(BERT 계열) — 중간 지점("큰 백본 + 결정 헤드").
- **허와 실**: Decision Index는 자사 벤치 — 평가 프로토콜 공개 여부 미확인. SGD·ACOS 등에서 크게 지는 것은 "대화·속성 추출" 태스크가 설계 범위 밖이라는 신호(범위 밖을 지는 것은 결함이 아닐 수 있으나 문서화 필요).
- **액션**: 분류 워크로드 1건 벤치마크 후보(보류 — 배치 우선순위 아님).

## 관련 페이지
- [[Qwen4-35B-A3B]] — 백본(safetensors 바이트 동일 확인 · dl30 331,870 · ♥10,019)
- [[Qwen]] — 소속 갱신
- [[결정-모델]] — 🆕 신설 개념(이 소스 n=1)
- [[System-One-모델]] — 1회 순전파 결정이라는 공통 구조(직접 인용 관계는 미확인)
- [[DeepSeek-V4.1-Flash-1214]] — 같은 배치: 계획·생성 모델 ↔ 결정 전용
- [[Cloudflare]] — 소속 갱신(인프라 기업의 모델 출하 2번째 볼트 좌표)

## 원본
- 출처: https://huggingface.co/Cloudflare/clef-2
- 신뢰도: ⭐⭐⭐ (카드·API 실측 · Apache-2.0 — Decision Index는 자사 벤치)

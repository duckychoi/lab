---
title: llamaindex (LlamaIndex)
type: entity
domain: local-llm
tags: [entity, huggingface, organization, document-parsing, rag, benchmark]
created: 2026-12-02
updated: 2026-12-02
sources: [OCRia-1.md]
reliability: medium
---

# llamaindex (LlamaIndex)

**HF 조직**: https://huggingface.co/llamaindex — **모델 7개**(볼트 API 12-02 실측)

> [!insight] 핵심 인사이트 — 문서 파싱 모델과 "자기 벤치" 관리 주체가 같은 조직
> RAG 프레임워크 LlamaIndex의 HF 조직. 볼트 첫 언급은 [[liteparse]]였고 [[OCRia-1]](12-02 · ParseBench 2 85.24 · dl30 43,218)가 신설 트리거. 🎯 **OCRia-1 카드가 스스로 명시**: "ParseBench는 LlamaIndex가 관리" — **모델 제작자와 벤치 관리자가 동일**한 이해충돌 구조를 공개하는 조직([[자기제한-명시]] 긍정이자 구조적 유의점: ParseBench 2 1위 인용 시 이 구조를 병기해야 한다).
- 계열: OCRia-1(4B) · **OCRia-nano-1(8.1M · 12-03 등재)** · GGUF 별도 저장소(OCRia-1-GGUF).
- ⚠️ GitHub 조직(run-llama)과는 별개 트래킹 — 볼트는 HF 쪽만 실측.

## 🔄 2026-12-03
- 🆕 **[[OCRia-nano-1]]** 등재 — 수집기 "다음 후보"를 **4배치 연속** 언급(11-29~12-02) 후 등재. 4B 교사([[OCRia-1]])를 1/500(8.1M)으로 증류 — CPU · WASM 브라우저 실행. dl30 20,043 · ♥436. $2M 게이트 + **LlamaParse/LlamaCloud 경쟁 파싱 서비스는 규모 무관 상용 라이선스** 원문 확인. 교사-학생 증류 = [[원본-파생-역전]] 의 재포장 축과 다른 파생 유형.

## 관련 페이지
- [[liteparse]] — 첫 언급 · [[OCRia-1]] — 신설 트리거
- [[자기제한-명시]] — 자기 벤치 명시 · [[Qwen3.5-4B-3D-Coder]] — 같은 base(Qwen3.5-4B) 사용처
- [[kordoc]] — 도구 파서 대조 상대 · [[local-llm]]

## 원본
- 조직: llamaindex — HF 조직명
- 확인: ✅ HF API 조직 모델 수 7 · OCRia-1 dl/♥(12-02 실측) · 🔴 GitHub 측 조직 관계(run-llama와의 운영 관계) 미확인
- 신뢰도: ⭐⭐⭐ (확립된 오픈소스 생태계 · 단 자기 벤치 구조 병기 필수)

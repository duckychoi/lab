---
title: "Mistral-Multimodal-Embed-1B — 이미지·영상·다국어 텍스트를 하나의 1,024차원 공간에 임베딩하는 1.24B 오픈 가중치 모델, 4B 이하 13모델 중 이미지·영상 검색 1위 (Mistral AI, 코드명 Clipstral)"
type: source
domain: local-llm
tags: [local-llm, multimodal-embedding, dual-encoder, video-retrieval, image-retrieval, zero-shot-classification, multilingual, clip, apache-2.0, ai-news, self-limiting]
created: 2026-12-08
updated: 2026-12-08
sources: [https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B]
reliability: medium
---

# Mistral-Multimodal-Embed-1B — mistralai/Mistral-Multimodal-Embed-1B

**URL**: https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B
**지표**: dl30 **8,338**(볼트 HF API 실측 2026-12-08 · 수집기 값 정확 일치, 대차 0) · ♥789 · trendingScore 32위 · Apache-2.0 · 게이트 없음 · 생성 2026-11-18 · 수정 2026-12-01

## 핵심 인사이트
> [!insight] **"1.24B 듀얼 인코더가 이미지·영상·텍스트를 한 공간에 — 4B 이하 13모델 중 검색 축 1위"**
> 듀얼 인코더 구성: **비전 ViT 409M + 시공간 인코더 50M + 텍스트 타워 783M**(합 1.24B) — 하나의 1,024차원 공간. 이미지는 **원본 해상도·비율 유지(224–1036px)**, 영상은 **16프레임**, 텍스트는 13.1만 다국어 토크나이저. 카드 벤치(37개 벤치 · 4B 이하 13모델 비교): **이미지 검색 R@1 80.2(1위** · 차점 Qwen3-VL-Embedding-2B 77.5) · **영상 검색 64.0(1위)** · 이미지 분류 79.2(2위 · PE-Core-G 81.6) · 영상 분류 57.0(2위 · Qwen3-VL-Embedding-2B 57.8) · XM3600 36개 언어 R@1 59.7. 용도: 텍스트↔이미지/영상 검색 · 이미지·영상 쿼리 검색 · 제로샷 분류 · 중복 제거. 🏆 범위 한계 명시([[자기제한-명시]] 긍정): **약 1분 이내 짧은 영상** · **이미지+텍스트 결합 입력 불가** · **문서·OCR·코드는 대상 외** — 적용 범위를 스스로 좁혀놨다.

> [!warning] **지는 칸 병기 — 8B급에는 열세, 수치는 "데이터셋별 최고값" 방식**
> 8B급 Qwen3-VL-Embedding-8B(이미지 82.7 · 영상 66.2)보다 낮음 — 파라미터 절감과 트레이드오프 관계이며 분류 축은 2위. 벤치 수치는 **"해상도 4종 × 변환 3종 중 데이터셋별 최고값"** 방식 — 단일 고정 설정 통과 점수가 아니라 최고 조합 인용이라 동일 설정 재현 시 이 값이 안 나올 수 있다. `trust_remote_code=True` 필요(커스텀 코드 로드 전제 — 배포 전 코드 리뷰 대상).

## 도메인별 추출 (local-llm)
- **실용성 판단**: **로컬 임베딩 후보** — Sentence Transformers로 로드 가능, CPU(float32)도 테스트됨, 게이트 없음 Apache-2.0. 1.24B라 엣지/CPU 상시 상주 가능성 — 단 지연시간·메모리 수치는 카드에 없음(**미확인**), 실측 필요.
- **메모리 아키텍처**: RAG/검색 인프라의 **임베딩 레이어** — 듀얼 인코더라 이미지·영상·텍스트를 같은 1,024차원 공간에 밀어 넣어 벡터 인덱스 하나로 통합. 이미지+텍스트 결합 쿼리 불가는 아키텍처 제약(멀티모달 RAG의 "텍스트 힌트 추가 이미지 쿼리"는 이 모델로 불가).
- **Hermes(ChinameBot) 적용**: **YES 후보** — 영상 클립 · 썸네일 검색 · 중복 제거 용도. 문서·OCR·코드는 대상 외라 문서 인제스트는 [[granite-docling-v2-2b]] 계열 파서와 **역할 분담** — 임베딩(찾기)과 파싱(읽기) 분리.
- **트레이드오프**: 1.24B vs 8B — 이미지 검색 80.2 vs Qwen3-VL-Embedding-8B 82.7 · 영상 64.0 vs 66.2 — **파라미터 약 6.5배 차이에 격차 2.5점/2.2점(R@1)**. 검색 1위 · 분류 2위 — 검색 특화 성격.
- **오픈소스 구현체**: mistralai/Mistral-Multimodal-Embed-1B · Apache-2.0 · 게이트 없음 · 코드명 Clipstral · Sentence Transformers 지원 · trust_remote_code 전제.

## 관련 페이지
- [[Mistral-AI]] — 제작 조직
- [[HuggingFace]] — 배포 및 지표 출처
- [[Qwen]] — 비교 상대(Qwen3-VL-Embedding 2B/8B)
- [[granite-docling-v2-2b]] — 문서·OCR 담당(이 모델의 대상 외 영역)과 역할 분담
- [[자기제한-명시]] — 범위 한계 명시(긍정)
- [[local-llm]] — 소속 도메인

## 원본
- 출처: https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B
- 검증: 볼트 HF API 실측 2026-12-08 — **dl30 8,338 · ♥789 · 생성 2026-11-18 · 수정 2026-12-01 · Apache-2.0 · 게이트 없음 — 수집기 값 정확 일치, 대차 0**. 벤치 수치는 카드(수집기 판독) 인용
- 신뢰도: ⭐⭐ (본문·벤치 직접 판독 미실시 · 최고값 방식 벤치 · 지연/메모리 수치 미확인)
- 한계: 벤치 수치 인용 시 "데이터셋별 최고값 방식" 병기. CPU 테스트는 카드 진술만. trust_remote_code 커스텀 코드 내용은 이번 수집에서 미확인.

---
title: Amazon (Amazon.com, Inc.)
type: entity
domain: local-llm
tags: [entity, 기업, 빅테크, diffusion-lm, usa]
created: 2026-10-03
updated: 2026-12-13
sources: [HC-DLM.md, Ergo.md]
reliability: high
---

# Amazon (Amazon.com, Inc.)

> [!insight] 볼트 유입 경로 — **API 가 아니라 PDF 가 찾아냈다**
> **2026-10-03 배치 [[HC-DLM]]** 의 공동 소속. 🔴 **HF 논문 API `organization` 은 `UIUC-CS` 만 보고했고 Amazon 은 나타나지 않았다.** 볼트가 PDF 를 열어 저자 각주를 읽고서야 발견했다.
> ⇒ 📌 **이 엔티티의 존재 자체가 "API 단일 필드가 소속을 숨긴다"의 증거다** → [[복합지표-분해]].

## 볼트 관측 사항

- **[[HC-DLM]]** (2610.02193) — **Huidong Liu** (Amazon.com, Inc.), 공저자 4명은 [[UIUC]].
  - 🎯 **산학 공동 연구**이고 Amazon 쪽 기여 범위는 논문에 명시되지 않는다.
  - 🔴 **Amazon 자원(컴퓨트/데이터) 사용 여부 미확인** — 감사(acknowledgement) 절 미열람.

> [!question] 미해결 질문
> - Amazon 의 이 연구 참여가 **제품 방향(Bedrock·Titan 등)과 연결되는지** 미확인.
> - 볼트에 Amazon 관련 소스가 이 1건뿐이다. **AWS/Bedrock 쪽 소스가 수집기 선발창에 들어온 적이 없다** → 📌 [[선발창-누락]] 후보 영역.

## 관련 페이지
- [[HC-DLM]] · [[UIUC]]
- [[복합지표-분해]] · [[선발창-누락]]
- [[local-llm]]

## 원본
- PDF 실측: `arXiv:2610.02193v1` 저자 각주 2 — *"2Amazon.com, Inc."*
- 신뢰도: ⭐⭐⭐⭐⭐ (PDF 1차 문서 확인) / 🔴 참여 범위는 미확인

## 🔄 2026-12-06
- 🆕 [[Ergo]] — Amazon 첫 오픈 가중치 코딩·에이전트 모델(1.1T MoE · 활성 55B · MXFP4 626GB · 12-01 공개). "1위"는 자체 벤치 FMR-Bench(65.4) 한정 — 공개 벤치 다수에서 Kimi K3.1 Pro에 짐을 표에 명시 + 한계 절("첫 시도 정확도는 최강 폐쇄 모델에 뒤짐") 자인. 라이선스 신구간: 상업·재배포 허용 + **MaaS 사업자 연매출 $2천만 초과 시 별도 계약**(지역 제외 없음 · 원문 확인) — Bedrock $1/$3 per 1M 병행.
- [[HC-DLM]](2610.02193)에 이어 소스 2건째 — 아마존 모델 공개가 연구 논문에서 오픈 가중치 제품으로 확대되는 전환점 기록.

> [!update] 2026-12-13 — 🆕 [[StruC]] 소속 확정(수집기 표기 → 프로젝트 페이지 실측)
> 볼트 프로젝트 페이지 열람(12-13): StruC(arXiv 2612.15910) 저자 4명 — Mingrui Zhao(1저자)·Pengkai Zhu **Simon Fraser University(1저자 인턴십)+Amazon** 소속 실측 확정. 🔴 프로젝트 페이지 **수치 표 0건**(정성 평가만) · 코드 "Code pending approval" 미공개([[선언된-구현체-공백]] 후보). Amazon 소속의 이미지·그래픽 표현 연구는 볼트 좌표 처음([[Qwen-SVG]]는 Alibaba).

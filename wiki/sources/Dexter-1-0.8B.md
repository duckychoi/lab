---
title: "Dexter-1-0.8B — 컴퓨터 사용용 0.8B VLA(플래너 모델의 '손' · 133ms 예측 · SteelmanLabs)"
type: source
domain: local-llm
tags: [local-llm, vla, computer-use, gui-control, small-model, planner-executor, steelmanlabs]
created: 2026-12-16
updated: 2026-12-16
sources: [https://huggingface.co/SteelmanLabs/Dexter-1-0.8B, https://github.com/Steelman-Labs/dexter]
reliability: medium
---

**모델**: SteelmanLabs/Dexter-1-0.8B · dl30 **1,572**(볼트 HF API 재확인 · ♥**518**) · robotics · Apache-2.0 · 생성 2026-12-10 · 베이스 Hcompany/Holo-3.1-0.8B 파인튜닝 · 서버·클라이언트·MCP: Steelman-Labs/dexter · 📌 virattt/dexter(금융 리서치 · 볼트 기보유)와 **동명이인**([[동일대상-분리오판]] 좌표)

## 핵심 인사이트
> [!insight] VLA가 로봇 팔에서 화면 커서로 — 0.8B 모델이 LLM 플래너의 "손" 역할만 전담하는 역할 분해 설계
> "Apply 버튼 클릭" 같은 짧은 지시를 받아 화면을 **영상으로 보고**(최신 프레임 + 200ms 전 프레임 + 커서 주변 확대 + 최근 2초 마우스 상태) 커서를 직접 조작(이동·클릭·드래그·스크롤 등), **약 133ms마다 예측 → 33ms 간격 마우스 상태 4개로 실행**. LLM 플래너의 "손" 역할 설계 — 계획은 큰 모델, 조작은 소형 전용 모델이 분담. 자사 하니스 결과: gpt-6.2-sol 플래너 + Dexter로 Stagehand HardBench **92.1%**(과제당 $0.80 · 120초) vs Claude Code+claude-fable-5-2 **92.0% · $1.24 · 378초**, ComponentBench **98.9% · 9.1초**(사람 4.8초) — 🔴 **비용엔 Dexter GPU 시간 제외** 병기.

> [!warning] 벤치 비교 조건과 로컬 속도 한계
> ① 비용 비교에 Dexter GPU 시간 미포함 — 완전 비용 비교가 아님([[표-부분인용]] 사촌). ② 성공률 92.1 vs 92.0은 사실상 동률 — 차별점은 시간(120초 vs 378초)·비용. ③ **4090급 GPU 권장, Mac 로컬은 스텝당 700ms+로 품질 저하 자인** — "로컬에서 빠른 손"은 고급 GPU 전제. ④ 자사 벤치(Stagehand/ComponentBench) — 제3자 재현 없음.

## 도메인별 추출 (local-llm 템플릿)
- **실용성 판단**: 0.8B · Apache-2.0 — 4090급에서 133ms/스텝(자사 수치). 실배포는 플래너 모델(API) + 로컬 손(GPU) 조합.
- **메모리 아키텍처**: 해당 없음 — 대신 **상태 관찰 입력**(과거 프레임·마우스 상태 히스토리)이 짧은 시간축 메모리 역할.
- **Hermes 적용**: 브라우저 자동화 파이프라인의 조작 계층 후보 — 플래너(Claude Code 등) + Dexter 조합 실험 가치(actionable 등록).
- **트레이드오프**: 속도·비용(자사 수치 기준 Claude Code 대비 시간 1/3) ↔ GPU 전제 · 자사 벤치 · 동률 성공률.
- **오픈소스 구현체**: 가중치(Apache-2.0) + 서버/클라이언트/MCP 레포(Steelman-Labs/dexter).

## 관련 페이지
- [[VLA]] — 갱신: "컴퓨터 사용" 칸 신설(로봇 ↔ GUI 양극)
- [[Touch-in-the-Loop]] — 같은 배치 액션 모델 양극(화면 커서 ↔ 물리 접촉 · 시간척도 계층 공통)
- [[dexter]] — 동명이인(virattt 금융 리서치) — 분리 기록
- [[clef-2]] — 같은 배치 역할 분해(결정 헤드 ↔ 조작 헤드)
- [[DeepSeek-V4.1-Flash-1214]] — 병렬 툴콜(계획 모델의 실행 속도 축)
- [[serena]] — 코드 조작 손 ↔ 화면 조작 손

## 원본
- 출처: https://huggingface.co/SteelmanLabs/Dexter-1-0.8B · https://github.com/Steelman-Labs/dexter
- 신뢰도: ⭐⭐⭐ (API dl·♥ 실측 · Apache-2.0 — 벤치는 자사 하니스 · GPU 시간 비용 미포함)

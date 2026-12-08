---
title: KAIST (한국과학기술원)
type: entity
domain: slam-3dgs
tags: [entity, university, korea, cvlab-kaist, 4d-understanding]
created: 2026-12-03
updated: 2026-12-06
sources: [Quartet4D.md, DriveBlox.md, Grounded-Policy-Learning.md]
reliability: high
---

# KAIST (한국과학기술원)

한국 대학. 볼트 최초 등재(12-03 배치). HF 조직 표기 "KAIST AI", GitHub 조직 **cvlab-kaist**.

## 볼트 관측

- **[[Quartet4D]]** (arXiv 2612.04349 · 12-03 페이지 3위 · 업보트 49) — 질문 정렬 상대 궤적으로 4D QA +11점. 코드 cvlab-kaist/Quartet4D ★9 · `languages`={} 코드 0(논문 당일 생성).
- **[[DriveBlox]]** 저자(Seungryong Kim) 계열과의 연결 — 12-03 페이지 상위권에 KAIST 계열 2편(Quartet4D · 5위 밖 WAMderer 동일 cvlab-kaist) — 수집기 편중 기록.

## 관련 페이지
- [[Quartet4D]] · [[DriveBlox]] · [[University-of-Michigan]] · [[slam-3dgs]]

## 🔄 2026-12-06
- 🆕 [[Grounded-Policy-Learning]] (arXiv 2612.04357 · 업보트 34 · 12-02 게재) — KAIST AI 4인 · 코드 yanghyeonseo/GPL ★3. 반사실 화면 쌍(DPO+mDPO)으로 CUA "화면 무시" 편향 교정 — Qwen3.5-9B OSWorld-Verified 37.6 → 48.0(+10.4pp) · UI-Venus OS 범주 −4.2 하락 명시 · 3회 반복 평균·표준편차 공개. [[Quartet4D]] · [[DriveBlox]]에 이어 3번째 소스 — KAIST 계열이 4D/월드모델에서 CUA 학습으로 영역 확대.

## 🔄 2026-12-08
- 🆕 [[ManyUp]] (arXiv 2612.10935 · 업보트 31 · 12-08 페이지 4위 · 게재 12-04 — 볼트 arXiv XML 실측 일치) — KAIST AI · 코드 cvlab-kaist/ManyUp ★8. 고정 파운데이션 모델(DINO 계열)의 저해상도 패치 특징을 **여러 시점에서 1회 순전파**로 픽셀 해상도까지 올리며 시점 간 일관성 정렬 — 기하 모델의 3D 포인트맵을 다리로 사용, 각 픽셀이 모든 뷰의 최근접 3D 패치 K개에 어텐션. 한 번 학습하면 미지 백본에 재학습 없이 적용. 주장: 오픈 어휘 분할에서 NeRF-DFF·Feature-3DGS(장면별 최적화) 상회 · C3G·IGGT(순전파)는 뷰 증가 시 악화, ManyUp은 16뷰 mIoU 전 설정 1위. 🏆 [[자기제한-명시]] 긍정 후보(한계 절 — 미관츠 개념 복원 불가 · 포인트맵 오류·동적 장면 저하 · 시공간 압축 표현 직접 적용 불가) · 🟡 [[한정어-탈락]] 후보("consistently outperforms" — 표 전체 대조 미완료) · 🔴 구체 표 수치 미추출(수집기도 주장 문장만 확인). [[Grounded-Policy-Learning]]에 이어 KAIST AI의 인지/로봇 축 지속.

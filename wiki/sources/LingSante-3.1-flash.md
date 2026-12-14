---
title: "LingSante-3.1-flash — inclusionAI 의료 특화 오픈웨이트 MoE 560B·활성 25B(업보트 89 · 12-14 1위): 초록에 벤치마크 수치가 0건 — 'strong performance'와 'GPT-6 Astra에 2위'만 쓴 수치 부재형 발표"
type: source
domain: ai-news
tags: [ai-news, hf-paper, medical, moe, on-policy-distillation, mid-training, post-training, open-weights, 수치부재형, inclusionai]
created: 2026-12-14
updated: 2026-12-14
sources: [https://huggingface.co/papers/2612.16318, https://huggingface.co/inclusionAI/LingSante-3.1-flash]
reliability: medium
---

# LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence

**URL**: https://huggingface.co/papers/2612.16318 (arXiv 2612.16318)
**지표**: 업보트 **89**(12-14 HF papers 페이지 1위 · inclusionAI) · 게재 **2026-12-10**(v1 — 볼트 arXiv XML 실측과 일치) · 가중치 https://huggingface.co/inclusionAI/LingSante-3.1-flash 공개 · 다운로드·좋아요 수: 미확인(가중치 레포 메타데이터 실측 미실시)

## 핵심 인사이트
> [!insight] **"560B 의료 MoE가 벤치마크 표 없이 1위에 올랐다 — 발표 방식 자체가 관측 대상"**
> inclusionAI의 의료 특화 오픈웨이트 MoE — **총 560B · 토큰당 활성 25B · 1M 토큰 컨텍스트**(가중치 카드 직접 판독) · 베이스는 동사 조직의 Ling-3.1-flash(아키텍처 유지). 학습 파이프라인: **2.4T 토큰 의료 코퍼스 사전학습(native medical-mixed pretraining)** → 진단경로·증례·도구사용 궤적의 **미드트레이닝** → 검증가능 과제 기반 사후학습(task-specific RL). 증류축: **다중 교사 on-policy 증류(MOPD)** + **교사와 다른 정답을 보존하는 E-MOPD** — RL로 얻은 능력을 증류로 통합한다는 설계. 🏆 **초록에 벤치마크 수치 0건** — "strong performance"뿐. 유일한 서열 주장은 모델 카드의 **"의료 전문가 행동 정렬 벤치마크에서 GPT-6 Astra에 이어 종합 2위"**인데 이것도 **수치 없는 순위**다. 🏆 [[한정어-탈락]]과의 구분: 볼트가 추적한 탈락 사례는 **수치가 있던 주장에서 한정어가 떨어진 것** — 이건 애초에 수치가 없으니 탈락이 아니라 **"수치 부재형"**으로 별도 구분해 기록한다. 트렌딩 1위(업보트 89)는 **수치 없는 발표도 의료 도메인에서 상위 유입을 얻는다**는 관측점. 🏆 [[온폴리시-증류]] 계보와의 접점: 볼트 개념 페이지가 추적한 변형 축(목적함수·교사 선택·계수 최적화 — [[DN-MOPD]]·[[P2-MOPD]])에 **"교사와 다른 정답 보존"(E-MOPD)이라는 새 축 후보** — "MOPD"라는 동일 어휘를 쓰므로 계보 소속은 높은 확신, 단 **볼트가 이 계열의 본문을 판독하기 전까지는 변형 등록이 아니라 참조만**.

> [!warning] 본문·벤치 표 미판독 · "의료기기 아님" 면책은 카드가 직접 명시 · 수치 검증 경로가 현재 없다
> 볼트는 arXiv XML로 **제목·게재일만 확인** — 논문 본문·벤치 표 미판독. 모델 카드의 성능 섹션은 **벤치마크 요약이 텍스트가 아니라 이미지 1장**(jpeg 링크) — 텍스트 파싱 불가, "leading performance among open-source models" 등 서술형 주장만 열람. 🟡 **안전 문구는 수집기 카드에 없던 중요 내용**: 카드가 *"research and evaluation 용도 · 의료기기 아님 · 진단·처방·치료의 독립적 근거로 사용 금지"*를 명시 — 560B 의료 모델의 실사용 경계선이 제작자 스스로 그어져 있다. 2.4T 의료 코퍼스의 출처·라이선스, 미드트레이닝 데이터 구성은 본문 판독 전까지 **미확인**.

## 도메인별 추출 (ai-news)
- **실용성 판단**: **NO(당장) — 관측 가치는 YES.** 활성 25B MoE는 자체 호스팅 진입장벽이 높고, 성능 근거가 수치 없는 서술형 주장 단계. 다만 **560B급 의료 특화 오픈웨이트라는 것 자체**가 신호 — 의료 도메인에서 오픈 진영이 프론티어급 총 파라미터를 출하하기 시작했다는 사건 기록.
- **[[medgemma-2]]와의 대조 축(같은 배치)**: 구글 의료 Gemma 계열(E4B 소형 instruct · 26B-A4B MoE — Health AI Developer Foundations 라이선스·게이트)은 **소형·게이트형**, LingSante는 **대형·비게이트·MIT**. 같은 날 트렌딩에 "의료 특화"가 두 갈래(구글: 규제 친화 소형 / inclusionAI: 프론티어 오픈)로 동시 등장 — 의료 AI의 오픈웨이트 축이 확장 중이라는 교차 관측.
- **[[온폴리시-증류]] 계보 등재 관점**: 볼트 계보(12-13 [[Nanbeige4.3-3B]]까지 15건 이상 소스)가 추적하던 OPD 변형 축에 (1) **다중 교사**(multi-teacher), (2) **교사와 다른 정답 보존**(E-MOPD) 후보가 추가 — 특히 E-MOPD는 "교사가 틀린 정답을 학생이 유지하게 두는" 반교사 정렬 문제([[DOPD]] 계열의 특권 착각 논점)와 접점이 있어 보이나, **본문 판독 전까지는 명칭만 기록**하고 메커니즘 단정 금지.
- **트레이드오프**: 1M 컨텍스트 + 진단경로·도구사용 궤적 미드트레이닝은 에이전트형 의료 워크플로우(다단계 작업 수행) 설계 — 단순 QA 모델이 아니다. 반면 수치 부재 + "2위" 순위 주장은 **독립 검증 불가 상태에서 채택 근거로 못 쓴다** — "strong performance"는 인용 시 원문 그대로 따옴표 필수.
- **오픈소스 구현체**: 가중치 HF(ModelScope·Computrix API 병행) · **MIT 라이선스** · 게이트 여부: 카드 README는 열렸으나(401 아님) 가중치 레포의 gate 메타데이터 실측 미실시 — **미확인**.

## 관련 페이지
- [[inclusionAI]] — 제작 조직(기존 엔티티)
- [[온폴리시-증류]] — MOPD/E-MOPD가 속한 계보(12-13 [[Nanbeige4.3-3B]] "SFT와 RL 사이" 축의 다음 변형 후보)
- [[medgemma-2]] — 같은 배치 의료 특화 대조 축(포크 D 생성 중 — 링크만 선행)
- [[한정어-탈락]] — "수치 부재형"을 탈락과 구분해 기록한 정방향 관련 사례
- [[DOPD]] — 교사-학생 정렬 비대칭 논점(E-MOPD 접점 후보 — 본문 판독 전까지는 참조만)
- [[ai-news]] — 소속 도메인

## 원본
- 출처: https://huggingface.co/papers/2612.16318 · 가중치: https://huggingface.co/inclusionAI/LingSante-3.1-flash
- 검증: 볼트 arXiv XML 실측 2026-12-14 — **제목·게재일(2026-12-10, v1) 일치** · **논문 본문·벤치 표 미판독**(수치 전무 확인은 수집기 카드 초록 판독 인용 + "strong performance" 문구만 교차) · fork B 재확인 2026-12-14: **가중치 레포 카드 README 직접 판독 성공(401 아님)** — 560B/25B/1M 컨텍스트 · Ling-3.1-flash 베이스 · MIT · 의료기기 아님 면책 · "GPT-6 Astra에 이어 2위" 문구 확인 · 벤치 요약은 이미지 1장(텍스트 미제공) — 업보트 89·페이지 1위는 수집기 값(재검증 미실시)
- 신뢰도: ⭐⭐ (본문 미판독 · 벤치 수치 0건 — 성능 주장 전량 서술형 · 가중치 메타데이터(라이선스·크기)는 직접 판독 — high)
- 한계: "2위" 순위의 평가 대상 목록·기준표가 텍스트로 미공개 — 재현 불가 · E-MOPD 메커니즘(정답 보존의 정확한 정의)은 본문 판독 전까지 추측 금지 · 2.4T 의료 코퍼스 구성·출처 미확인 · 수집기의 "MOPD/E-MOPD로 RL 능력 통합" 요약도 초록 기반 — 본문 대조 미실시

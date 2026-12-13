---
title: "MiDiVLA — 잠재 행동의 스케일 분할: 가장 거친 스케일이 유일한 '새지 않는' 자리다"
type: source
domain: slam-3dgs
tags: [slam-3dgs, hf-paper, robotics, vla, latent-action, pretraining, 임바디드-AI, 도메인재판정]
created: 2026-12-13
updated: 2026-12-13
sources: []
reliability: medium
---

# MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos (arXiv 2612.16918)

**HF**: https://huggingface.co/papers/2612.16918 · **arXiv**: 2612.16918 · **게재 2026-12-10**(볼트 arXiv XML 실측 일치)
**지표**: 업보트 **37** — HF 데일리 페이퍼 2026-12-11 페이지 8위(수집기 관측 2026-12-13T09:0xZ) · 저자 **10명**(Weiyu Zhao, Haozhe Xie, Shuo Yang 외) · comment: Project page https://weiyu0726.github.io/midivla/
**소속**: **Harbin Institute of Technology 주도**(NTU · Shandong University · Tsinghua University · Raytron 협력 — 볼트 프로젝트 페이지 열람 2026-12-13)
**코드**: github.com/Weiyu0726/MiDiVLA **★28**(볼트 GitHub API 실측 — HF API 표기값 ★28 정확 일치 · Python · 🔴 **라이선스 없음** · fork 0 · created 2026-12-08 · push 2026-12-11)
**볼트 지위**: 🆕 신규 — arXiv ID 볼트 대조 0건

> [!note] ⚖️ 도메인 재판정 — 수집기 `ai-news` → 볼트 `slam-3dgs`
> 근거: 평가가 **SimplerEnv · 실제 Franka 조작**이고 대상이 **로봇 조작 VLA**다 — [[PyRUA-Coder]](12-12 · ai-news → slam-3dgs 재판정) 동일 선례. [[임바디드-AI]] 좌표. 🔴 경계 명시: SLAM · 3DGS 아님.

> [!insight] 🏆 핵심 인사이트 — **"어디에 압축하느냐가 무엇이 새는지를 결정한다"**
> 두 가지 경험 관찰이 설계를 만든다: ① 행동 정보가 **여러 양자화 스케일에 흩어져** 있다(어느 한 스케일에 갇혀 있지 않다) ② **가장 거친 스케일만이 상류로 새는 경로가 없다** — 외형 정보는 거친 스케일로 거슬러 올라갈 수 없으므로, 행동을 거기 배치하면 국소화가 가장 선명하다. 이 관찰 위에서 **degeneration constraint**로 시간적으로 중요한 동역학을 거친 스케일(S1)에 몰아넣고, 압축이 외형 고유 정보를 지우면서 **행동 관련 전이는 보존**되게 한다. 거기에 temporal composition branch가 프레임 고유 찌꺼기보다 **재사용 가능한 전이 동역학**을 승격시키면, 잠재 행동이 의사 라벨이 되어 **라벨 없는 인터넷 영상으로 VLA 사전학습**이 가능해진다.
> 📌 볼트가 다른 축에서 본 구조와 같은 골격: [[Encoded-Early-Used-Late]]의 *"읽히는 위치 ≠ 쓰이는 위치"* 처럼 **정보의 성질이 배치 위치에 의해 결정**된다. 압축의 새는 곳을 통제하면 텔레오퍼레이션 궤적 없이도 행동 라벨이 나온다 — [[Xiaomi-Robotics-VLA-Scaling]](로봇 데이터를 더 모은다)의 **반대 방향 해법**(영상에서 뽑아낸다).

> [!warning] 🟡 수치와 한정어 전부 보존 (초록 인용)
> | 수치 | 값 | 한정 |
> |---|---|---|
> | SimplerEnv | 52.1% → **64.6%** | 🔴 **"EgoDex 사전학습 시" 자기 전후 비교** — 절대 SOTA 주장 아님 |
> | 실제 Franka 4과제 | 38.7% → **61.7%** | 동일한 자기 전후 비교 |
> | LARY | *"경쟁력 있는 평균"* | 🔴 **수치 없음** — 로봇 중심 스플릿에서 강점만 서술 |
> - 전작 대비 LAPA · UniVLA보다 낫다는 주장은 **프로젝트 페이지 서술 기반**(본문 표 미판독 — 볼트 미확보).
> - 🔴 **코드 레포가 커뮤니티 검증 규모 0에 가깝다** — ★28 · fork 0 · 라이선스 없음(라이선스가 없으면 법적으로 재사용도 불명). [[선언된-구현체-공백]] 아님(레포는 존재)이나 **공개 완성도는 낮다**.
> - 🔴 **본문 미열람** — 초록이 SimplerEnv 문장에서 절단("it i…")이므로 전체 수치 세트는 본문에 더 있을 가능성.

## 도메인별 추출 (slam-3dgs)

- **현재 SOTA 맥락**: VLA 사전학습에서 라벨 없는 영상 경로(LAPA · UniVLA 계열)의 후속 — **다중 스케일 분해 + 거친 스케일 강제 배치**가 계열 내 새 처방. 절대 수치 대신 계열 내 비교 주장 상태.
- **실시간 가능성**: 해당 없음 — 추론 속도 주장 없음(사전학습 프레임워크 논문).
- **카메라 파이프라인**: 인터넷 영상 입력 — 텔레오퍼레이션 궤적 불필요가 데이터 파이프라인의 핵심 간소화.
- **응용 가능성**: 내가 만드는 것과의 연결점 — **행동 의사 라벨**은 로봇 관측 데이터가 없어도 영상 자료에서 행동 이해 모델을 만들 수 있게 한다. 임베디드 캡처(카메라 축)와 결합하면 "보고 배우는" 파이프라인의 데이터 층.
- **필수 레퍼런스**: EgoDex 사전학습의 구체 구성 · degeneration constraint의 정식화 · S1 이산 토큰의 어휘 크기.

## 관련 페이지
- [[PyRUA-Coder]] — 로봇 코드 에이전트(같은 도메인 재판정 계열) · [[RobotUse]] · [[임바디드-AI]]
- [[Language-Transfer-Robot-Policies]] — "측정이 문제"인 로봇 계열 · [[Xiaomi-Robotics-VLA-Scaling]] · [[Xiaomi-Robotics-U0]] — 데이터 스케일링의 반대 방향 해법
- [[Encoded-Early-Used-Late]] — 위치가 정보를 결정하는 공통 축
- [[Harbin-Institute-of-Technology]] · [[Tsinghua-University]] — 소속(NTU·Shandong 갱신은 본체 몫)
- [[Coding2Anything]] · [[EditAnimate]] · [[StruC]] · [[Code-as-Pixels]] — 같은 배치

## 원본
- 출처: https://huggingface.co/papers/2612.16918 (arXiv 2612.16918 · 프로젝트 https://weiyu0726.github.io/midivla/)
- 검증: 2026-12-13 볼트 — arXiv XML 실호출(제목 · published 2026-12-10 · 저자 10명 · comment **일치**) · 프로젝트 페이지 열람(소속 · S1 action bottleneck 서술 확인) · GitHub API 실호출(★28 · fork 0 · 라이선스 null · created 2026-12-08)
- 확인 범위: 🔴 **초록 + 프로젝트 페이지만, 본문 미열람** · 코드 레포 내용(학습 코드 · 체크포인트 유무) 미확인 · 미실행
- 신뢰도: ⭐⭐ **medium** — 자기 전후 수치는 명확하나 절대 비교 없음 · LARY 수치 없음 · 레포 완성도 낮음(라이선스 없음 · fork 0)

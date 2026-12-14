---
title: "Wan2.2 — 알리바바 오픈 비디오 생성 MoE(★19,840)가 84일간 push 없이 당일 +118로 트렌딩 — 볼트 관측 사상 최장 무활동 급상승이 뜻하는 것은 '트렌딩은 저장소가 아니라 파생 생태계를 센다'"
type: source
domain: video-saas
tags: [video-saas, github, video-generation, moe, diffusion, vae, image-to-video, trending-analysis, 무활동급상승, alibaba, comfyui, diffusers]
created: 2026-12-14
updated: 2026-12-14
sources: [https://github.com/Wan-Video/Wan2.2]
reliability: medium
---

# Wan2.2 — Wan-Video/Wan2.2

**URL**: https://github.com/Wan-Video/Wan2.2
**지표**: ★ **19,840**(볼트 GitHub API 실측 2026-12-14 · 수집기 12-14 일치 · 당일 **+118**) · Python · Apache-2.0 · 생성 2025-07-28(**16.5개월**) · 🔴 **최종 push 2026-09-21 — 84일간 push 없이 당일 +118** — 볼트 무활동 급상승 관측 **사상 최장**(기존 기록: [[icm-architect]] 44일, 12-07) → [[계수기-배수]] **무활동 급상승형 최장 기록**으로 등재

## 핵심 인사이트
> [!insight] **"레포는 얼어 있고 관심은 흐른다 — 마지막 push조차 개발이 아니라 커뮤니티 링크 추가였다"**
> 알리바바(Wan-AI) 오픈 비디오 생성 모델 2.2 본체 레포. 구조: **타임스텝별 전문가를 나눈 MoE 확산**(T2V/I2V A14B — 디노이징 단계를 전문가 모델이 분담, 계산비용 유지하며 용량 확대) · **16×16×4 압축 VAE**의 TI2V-5B(T2V+I2V 겸용, 720P@24fps, "4090급 소비자용 GPU에서 구동" 명시) · 음성 구동 **S2V-14B**(2025-08-26, TTS는 CosyVoice 연동) · 캐릭터 애니메이션/교체 **Animate-14B**(2025-09-19, 2025-11-13 Diffusers 통합 — README 뉴스의 마지막 항목). 학습 데이터 Wan2.1 대비 **이미지 +65.6% · 영상 +83.2%**(README 자기보고) + 조명·구도·콘트라스트·색조 라벨의 시네마틱 미학 데이터. ComfyUI·Diffusers 통합 완료(2025-07-28). 🏆 **84일 무 push + 당일 +118 = 볼트 무활동 급상승 신기록(44일 → 84일, 1.9배)**. 커밋 로그 직접 확인: 최종 push(2026-09-21T06:16Z)는 **"Add TalkVerse to Community Works" PR 병합** — 본체 개발 커밋이 아니라 README 커뮤니티 링크 추가. 그 전 push도 2026-03-17 "fix readme"·"Add Prompt Relay to community works" — **최근 9개월간 이 레포의 push는 전부 커뮤니티 워크 추가**다. 🏆 **해석: 트렌딩은 저장소의 활동이 아니라 파생 생태계·커뮤니티 사용을 측정한다** — 당일 +118의 주체는 Wan2.2를 새로 짓는 사람이 아니라 [[lightx2v]] 계열 가속 LoRA·ComfyUI 워크플로우를 **소비하는** 사람이다. 본체는 동결됐는데 관심 유입이 지속되는 상태.

> [!warning] README 수치는 전량 자기보고 · 후속 본체 레포는 미확인 · README 뉴스는 2025-11-13이 마지막
> +65.6%/+83.2%·"TOP performance among all open-sourced and closed-sourced models"는 **전부 README 자기주장 — 독립 벤치 인용 없음**(볼트가 본문 표를 검증한 적 없음). README 뉴스 타임라인은 2025-11-13(Animate-14B Diffusers 통합)이 마지막 — 이후 신규 모델 발표 없음. 🔴 **push 정체 원인**: 조직 전체 공개 레포 6개(GitHub API 12-14 직접 열람 — Wan2.2 · Wan2.1 · Wan-Animate-2 · Wan-Dancer · Wan-skills · diffusers 포크)에서 **Wan2.5 이상 본체 레포는 존재하지 않음** — "후속 버전으로 개발 이동" 가설은 **미확인**. 조직 내 2026-07-13 신설 파생 레포 2개(Wan-Animate-2 · Wan-Dancer)가 존재하므로 조직의 작업 자체는 이어지는 것으로 보이나, 어디서 본체 후속을 만드는지는 확인 불가.

## 도메인별 추출 (video-saas)
- **실용성 판단**: **로컬 영상 생성의 사실상 표준 베이스 — 단 "현재 개발 중인 베이스"로 보면 안 된다.** TI2V-5B는 720P@24fps를 4090급에서 돌리는 소비자 구간 선택지, A14B MoE는 품질 상위 구간. 수집기 판정("파생 생태계 LightX2V·FastVideo 등 큼")과 일치 — 볼트 실측으로도 [[lightx2v]] 조직이 Wan2.2-Distill-Loras(DL 132,337 · ♥296, 11-28 실측)를 별도 출하하며 파생 가속층이 표준 구성품으로 굳어 있다.
- **관찰 축 — [[계수기-배수]] 무활동 급상승형 신기록**: 12-07 [[icm-architect]](44일 무갱신 + 하루 +2,723)이 세운 기록을 **84일로 1.9배 경신**. 두 사례의 차이: icm-architect는 "확산(외부 유입)" 급상승, Wan2.2는 **성숙 생태계의 정상 상태** — ★19,840 규모에서 하루 +118이면 연간 +4만 궤적의 관심이 **본체 개발 0과 공존**한다. "트렌딩 지표에 뜬 레포 = 활동 중인 프로젝트"라는 수집기 표기의 함정이 이 사례에서 가장 극단적으로 드러난다.
- **Wan2.2를 베이스로 쓰는 볼트 소스와의 연결**: [[Wizard-World-Model]] · [[SolarWM]] · [[ViDecide]] · [[Comfy-Org-RelayVSR]]가 Wan2.2를 백본·비교 대상으로 언급 — [[world-models-2026-11]] 신디시스의 월드모델 계열에서 Wan 계열이 공용 기저를 담당. 본체 동결은 이 페이지들에 "기저는 더 이상 움직이지 않는다"는 전제를 추가한다 — 파생 쪽([[lightx2v]] 증류·LoRA)이 실질 진화 주체.
- **트레이드오프**: Apache-2.0 + ComfyUI/Diffusers 양쪽 통합은 재현·상용 진입장벽이 낮은 편. 반면 본체 push 정지 = **버그 수정·신규 해상도·후속 가중치의 상류 공급이 끊긴 상태** — 채택 시 파생 생태계([[lightx2v]] · ComfyUI 커스텀 노드)가 사실상 유지보수 주체라는 점을 전제해야 한다.
- **오픈소스 구현체**: 추론 코드 + 가중치 전량 공개(HF Wan-AI 조직 · ModelScope) · 논문 arXiv 2503.20314(Wan: Open and Advanced Large-Scale Video Generative Models). ComfyUI 공식 튜토리얼 문서 링크 동봉.

## 관련 페이지
- [[lightx2v]] — 파생 가속 조직(Wan2.2-Distill-Loras 등 증류·LoRA 출하 — 본체 대신 파생이 진화)
- [[Comfy-Org]] — ComfyUI 공식 통합(2025-07-28)
- [[Comfy-Org-RelayVSR]] — Wan2.2 언급 기존 소스
- [[Wizard-World-Model]] · [[SolarWM]] · [[ViDecide]] — Wan2.2를 백본/비교 대상으로 언급한 기존 소스
- [[world-models-2026-11]] — 월드모델 신디시스(Wan 계열이 공용 기저)
- [[계수기-배수]] — 무활동 급상승형 최장 기록 등재처
- [[icm-architect]] — 기존 기록 보유자(44일 — 이번에 84일로 경신)
- [[Alibaba]] — 제작 조직(Wan-AI)
- [[video-saas]] — 소속 도메인

## 원본
- 출처: https://github.com/Wan-Video/Wan2.2
- 검증: 볼트 GitHub API 실측 2026-12-14 — **★19,840 · 당일 +118 · Python · Apache-2.0 · 생성 2025-07-28 · push 2026-09-21**(수집기 카드와 전 항목 일치) · fork B 재확인 2026-12-14: GitHub API로 push 일치(2026-09-21T06:16Z · ★ 19,841로 카운트 드리프트 ±1 이내) · **커밋 로그 5개 열람 — 최종 push = "Add TalkVerse to Community Works" PR 병합, 이전 push(2026-03-17)도 커뮤니티 워크/README 수정** · Wan-Video 조직 레포 6개 전수 확인 — Wan2.5+ 본체 레포 부재 · README 직접 판독(선두 6,000자 — 뉴스 타임라인·모델 구조·데이터 주장 확인, 후반부 설치 가이드 미판독)
- 신뢰도: ⭐⭐⭐ (공식 저장소·메타데이터는 API 직검증 — high · 데이터 확대율·성능 주장은 README 자기보고 — 본문 표 미판독 · ★19,840)
- 한계: +65.6%/+83.2%는 비교 기준(Wan2.1 어느 시점·어떤 데이터셋 정의)이 README에 명시 안 됨 — 인용 시 "자기보고" 병기 필수 · "후속 버전으로 개발 이동" 가설은 조직 레포 전수 확인으로 반증 못 함(비공개 개발 가능) — **미확인으로 명시** · 당일 +118의 유입 경로(트렌딩 선정 기준·리퍼럴)는 관측 불가 — "파생 생태계 소비" 해석은 커밋·파생 레포 간접 증거에 기반한 추정

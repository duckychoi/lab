---
title: "Kandinsky-ImageSR-2.0 — 4B DiT 이미지 초해상도 ×1/×2/×4 (kandinskylab)"
type: source
domain: video-saas
tags: [video-saas, model, super-resolution, dit, image-upscale, gguf, comfyui, vram-efficient]
created: 2026-12-03
updated: 2026-12-03
sources: [https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0]
reliability: medium
---

**모델**: https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0 · **원본 dl30 5,452 · ♥573 · trendingScore 475(트렌딩 5위)** / 공식 GGUF(kandinskylab/Kandinsky-ImageSR-2.0-GGUF) dl30 **17,183**(30일 · 11-28 생성) — **Kolibri 선례: 순위는 공식 GGUF, URL은 원본(카드 정보 원본에 있음)** · **MIT**(번들 VAE는 FLUX.1-schnell Apache-2.0) · safetensors **3.96B**(3,958,950,976 — 볼트 API 일치) · **생성 11-24 · 수정 12-02(W4A8 ConvRot 공식 양자화 링크 추가 = 트리거)** · 코드 https://github.com/kandinskylab/kandinsky-image-sr (★271 · MIT)

## 핵심 인사이트
> [!insight] 텍스트 조건 0 · 26스텝 시각 변조 사전계산 — ×4 업스케일이 9.35GiB VRAM에 들어온다
> 제로 텍스트 조건 · 26스텝 시각 변조를 **미리 계산해 넣은** BF16 트랜스포머(7.39GiB) + FLUX VAE 번들의 diffusers 초해상도 모델. "creativity" 0–8 단계로 재생성 강도 조절(×4 기본 t=0.244). **카드 속도 실측(H100 80GB · 1024² · 3회 중앙값)**: ×1 0.172s · ×2 1.46s · **×4 4.04s**(컴파일+FA3), ×4 피크 VRAM **9.35GiB**, 2048² → 8192² **19.56s(H100 1장) / 11.88s(2장)**. GGUF Q8_0 컴파일 ×4 4.25s(BF16 대비 +5% — 양자화 비용이 거의 없음). 공식 경로: ComfyUI 노드 · INT8/W4A8 ConvRot · 영상용 Kandinsky 6.0 VSR 별도.

> [!warning] 🔴 화질 벤치 0건 — "×1 화질 개선"이라는 주장의 근거가 카드에 없다
> 확인 경로: 원본 카드 · GGUF 카드 · GitHub README 전문 — 표는 **속도 · creativity 범위뿐**, PSNR/LPIPS/사용자 평가 · 비교 모델 미기재. "×1 화질 개선"(같은 해상도에서 복원)이 핵심 판매점인데 그 품질 근거가 전무 — [[벤치마크-이미지-봉인]] 의 완전 부재형(봉인이 아니라 미측정). 자체 A/B 없이는 채택 근거 없음.

## 도메인별 추출 (video-saas)
- **기능 벤치마킹**: 썸네일/프레임 업스케일 후보 — VRAM 10GiB 안쪽 ×4(4.04s)는 소비자 GPU 12–16GB급에서 근접 가능. ComfyUI 노드 = 워크플로우 즉시 이식.
- **경쟁 우위 빈틈**: "×1 화질 개선"(업스케일이 아닌 복원) + creativity 조절 — 복원 강도를 프리셋으로 파는 SaaS 각.
- **프롬프트 패턴**: 텍스트 조건 0 — 프롬프트 엔지니어링 축이 없고 creativity t값 하나가 유일한 사용자 축.
- **원본-파생**: 공식 GGUF가 원본의 3.15배 — [[원본-파생-역전]] 재포장 축(공식 양자화) 사례.

## 관련 페이지
- [[kandinskylab]] (신설) · [[원본-파생-역전]] — 공식 GGUF 3.15배(17,183 vs 5,452) · "순위는 GGUF · URL은 원본" 6번째
- [[Comfy-Org]] 재포장 사례들과 같은 배포 축 · [[video-saas]]
- [[벤치마크-이미지-봉인]] — 품질 지표 미측정형(부재)

## 원본
- 출처: https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0 (+ -GGUF)
- 확인 범위: HF models API(원본 dl 5,452 · ♥573 · trending 475 · safetensors 3,958,950,976 · GGUF dl 17,183 · base_model 관계 — 전부 일치) · 카드 속도 표 · GitHub README 전문(수집기 12-03 판독 — 품질 벤치 부재 확인) · **실행 0**
- 신뢰도: ⭐⭐ (레포 ★271 · MIT · 속도 실측 상세 — 단 품질 근거 0)

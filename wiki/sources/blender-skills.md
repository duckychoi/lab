---
title: "blender-skills — Blender용 에이전트 스킬 95종(blender-director 자동 체이닝)"
type: source
domain: ai-news
tags: [ai-news, github-trending, agent-skills, blender, 3d, workflow, game-assets]
created: 2026-12-15
updated: 2026-12-15
sources: [https://github.com/arjun988/blender-skills]
reliability: medium
---

**모델/레포**: arjun988/blender-skills · ★**7,932**(당일 +328 — 볼트 GitHub API 2026-12-15 정확 일치) · TypeScript · MIT · 생성 2026-07-05 · 문서 blender-skills.vercel.app · README 전문 열람(10,525B)

## 핵심 인사이트
> [!insight] 스킬 95종을 "도구 목록"이 아니라 **감독이 있는 조직도**로 판 것
> `blender-director` 1종이 요청을 분석해 하드서피스 → UV → 머티리얼 → 최적화 → 엔진 익스포트(Unity/Unreal/Godot) 순서로 **스킬을 자동 연결**한다. 예: "게임용 SF 라이플 3k 트라이 PBR" → `hard-surface → uv-workflow → materials → asset-optimization → export-pipeline`. 개별 스킬이 아니라 **호출 순서가 자산**인 구조 — [[에이전트-스킬]]의 "스킬이 스킬을 호출" 축(12-13 khazix-skills agent-cast)에 이어 **"스킬 오케스트레이터"형 신설 후보**. 참조 이미지 매칭(카메라 매칭 → 형상 → 재질 → 조명 → 스크린샷 비교 **루프**)도 파이프라인 스킬로 제공 — 결과 비교로 되감는 측정 루프가 스킬 안에 내장돼 있다.

> [!note] 구성 (README 열람)
> 95종 = 모델링 · 프로덕션 · 테크니컬 · 파이프라인 · 아트스타일 · 호러팩 · 월드/무드 · 게임플레이 장르 디렉션. BlenderMCP 애드온으로 Blender 내부에서 직접 실행. 설치는 Claude Code(`.claude/skills/` 복사) · Cursor · Kiro · Codex 전부 지원. 워크플로우 파이프라인 6종 문서화: 히어로 하드서피스 · 게임 캐릭터 · 호러 환경 · 모듈러 키트 · Meshy 3D 생성 연동 · 참조 이미지 매칭. 리토폴로지 · LOD · 콜리전 프록시 등 게임 파이프라인 스킬 포함.

## 도메인별 추출
- **신뢰도**: ★7,932 / 당일 +328(트렌딩 상급) · MIT · README 열람. 단 스킬 프롬프트 품질·MCP 조작 정확도는 미검증 — 결과는 실행 좌우.
- **즉시 활용**: YES — `git clone` → `.claude/skills/` 복사만으로 실험 가능. 게임 에셋 블록아웃 자동화가 1차 후보.
- **6개월 영향**: 도메인 특화 스킬 팩 + 오케스트레이터 조합이 "전문 툴 대체"의 실제 형태가 되고 있는지 판정할 표본.
- **대체 관계**: Meshy 등 생성 AI 워크플로우와 공존(연동 스킬 존재). 블렌더 아티스트의 수작업 파이프라인 일부 대체.
- **허와 실**: "Senior Technical Art team" 은 마케팅어. 실체는 검증된 호출 순서 + MCP 조작 레시피. [[스킬-불변]] 관점에서 BlenderMCP가 가변 계층.
- **액션**: Claude Code에 설치해 블록아웃 1건 실험 → [[blender-director]] 라우팅 품질 관찰.

## 관련 페이지
- [[에이전트-스킬]] — 오케스트레이터형 신설 후보 갱신
- [[harness2]] — 같은 배치의 하니스 8구성요소 중 "skills" 계층을 도메인 팩으로 구현한 사례
- [[youtube-agent-skill]] — 같은 배치, 다른 도메인의 "스킬 팩 + 파이프라인" 동형 구조

## 원본
- 출처: https://github.com/arjun988/blender-skills
- 신뢰도: ⭐⭐ (스타 급상승 + README 열람 · 스킬 실행 미검증)

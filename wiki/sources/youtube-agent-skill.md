---
title: "youtube-agent-skill — YouTube 채널 운영 Claude 스킬 11종(훅→편집→유지율 루프)"
type: source
domain: video-saas
tags: [video-saas, ai-news, agent-skills, youtube, shorts, hook, retention, workflow]
created: 2026-12-15
updated: 2026-12-15
sources: [https://github.com/Jakeschincariol/youtube-agent-skill]
reliability: medium
---

**모델/레포**: Jakeschincariol/youtube-agent-skill · ★**10,128**(당일 +175 — 볼트 GitHub API 10,129 재확인 +1) · Python · MIT · 생성 2026-09-16 · README 전문 열람(5,294B) · "무료 · 가입 없음 · API 키 없음 · 연결 없음" 표방 · **업로드 기능 없음 — 게시는 사람이**

## 핵심 인사이트
> [!insight] 창작 파이프라인을 "생성"이 아니라 **측정→판정 루프**로 구성한 스킬 팩
> 훅 공식 21개로 대본 작성 + **테이크 낭비 전에 훅 점수화**, 제목+썸네일을 **한 쌍으로 린트**(따로 쓰면 클릭 표면이 두 번 말한다는 진단), 자막(SRT) → 무음·필러·재촬영 구간 **편집결정목록(EDL)**, 시청 지속률 CSV → **이탈 초(second)와 그 순간의 대사**를 알려줌, 롱폼에서 쇼츠 후보 추출, 니치 분석은 "채널 크기"가 아니라 **각 영상이 자기 채널 중앙값을 얼마나 이겼나**로 순위. ⇒ 생성 AI 툴이 "더 잘 만들어주는" 방향이라면 이 팩은 **"어디서 이탈했는지 되감는"** 방향 — [[video-saas]] 크리에이터 인사이트 축(사용자가 원하는 것 vs 툴이 주는 것의 갭)에서 갭을 메우는 쪽.

> [!warning] 휴리스틱 자인
> README가 명시: hookscore는 **숏폼 훅 74개로 보정한 휴리스틱**. 훅 점수는 검증된 예측기가 아니라 소표본 보정 지표 — 점수화 결과를 유지율 실측과 대조해야 가치가 생긴다(같은 팩이 retention 도구를 제공하므로 자기 검증 루프는 가능).

> [!note] 구성 (README 열람)
> 스킬 11종(`/yt-script` 등) + 의존성 없는 Python 도구 6종. 설치: `skills/yt-*` → `~/.claude/skills/` 복사, 또는 `/plugin marketplace add Jakeschincariol/youtube-agent-skill`. 챕터 생성은 YouTube 규칙 검증 포함. "Nothing gets published until you do it. These skills write. You upload."

## 도메인별 추출
- **기능 벤치마킹**: 측정 데이터(지속률 CSV·SRT)를 입력받아 **행동 가능한 결정목록**을 내는 UX — 내 SaaS의 "분석 보고서"가 아니라 "다음 컷 목록"을 주려면 이 형태.
- **크리에이터 인사이트**: 제목·썸네일을 쌍으로 검사, 니치 비교를 자기 중앙값 대비로 정규화 — 크리에이터가 실제로 하는 비교의 형태를 그대로 반영.
- **프롬프트 패턴**: 훅 공식 21개를 조건 분기가 아닌 점수화 대상으로 씀 — 공식 나열이 아니라 순위 매기기로 전환.
- **워크플로우**: 대본(훅 점수) → 게시 → 지속률 CSV → 이탈 분석 → 다음 대본. **루프가 팩 안에 닫혀 있다.**
- **디자인 레퍼런스**: 해당 없음(UI 없음 — CLI/스킬).
- **경쟁 우위 빈틈**: API 키·연결·가입 없음 = 진입장벽 제거. 업로드 안 함 = 플랫폼 정책 리스크 회피.

## 관련 페이지
- [[에이전트-스킬]] — "측정→판정 루프 내장" 축 갱신
- [[blender-skills]] — 같은 배치 동형: 스킬 팩 + 자체 파이프라인
- [[ACE-Music-V1-Flash]] — 쇼츠 BGM 공급처로 직결(같은 배치)
- [[Video-Generation-Agent-Harness]] — 영상 제작 에이전트 계열

## 원본
- 출처: https://github.com/Jakeschincariol/youtube-agent-skill
- 신뢰도: ⭐⭐ (★10,129 · README 열람 · 훅 점수 휴리스틱 자인 — 유지율 개선 효과 미검증)

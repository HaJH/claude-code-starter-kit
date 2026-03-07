# Claude Code Starter Kit

Claude Code를 처음 쓰거나, 제대로 세팅하고 싶을 때 쓰는 스타터 팩입니다.
추천 플러그인, 알림 훅, 스킬 템플릿, CLAUDE.md 가이드가 들어 있고,
Claude Code가 이 폴더를 읽고 사용자 환경에 맞게 대화형으로 설정을 도와줍니다.

## 포함된 것들

```
starter-kit/
  plugins.md                    <- 추천 플러그인 목록 + 설명 + 설정법
  permissions.md                <- 권한 설정 가이드 + 추천 허용 목록
  claude-md-template.md         <- CLAUDE.md 작성 가이드 + 템플릿 (글로벌/프로젝트)
  hooks/
    windows-toast.json          <- Windows 토스트 알림 훅 (응답 완료 알림)
  skills/
    review-code-template/       <- 코드 리뷰 스킬 (코딩 규칙 검사)
    refactor-review-template/   <- 구조 리뷰 스킬 (설계 품질 검사)
    marp-presentation/          <- 프레젠테이션 작성 스킬 (Marp 기반)
    designing-skills/           <- 스킬 설계 가이드 (대화형으로 의도 파악 후 작성)
```

**review-code + refactor-review** = 2단계 AI 리뷰 패턴:
코딩 컨벤션과 설계 품질을 독립된 관점으로 검증합니다.

## 사용법

Claude Code에서 이 폴더를 작업 디렉토리에 추가하고 아래 프롬프트를 입력하세요:

---

### Setup Prompt

```
이 폴더(starter-kit/)에 Claude Code 초기 설정 번들이 있어.
각 파일을 읽고, 내 환경에 맞게 설정을 도와줘.

순서대로 진행해줘:
1. 내 프로젝트 환경을 파악해 (언어, 프레임워크, Git 호스팅, 이슈 트래커 등)
2. plugins.md를 보고 어떤 플러그인이 적합한지 추천 → settings.json에 적용
3. hooks/ 예시를 보고 내 OS에 맞는 알림 훅 설정
4. permissions.md를 보고 내 작업 스타일에 맞는 권한 설정 추천 → settings.json에 적용
5. 기존 CLAUDE.md가 있으면 먼저 읽고, claude-md-template.md와 비교해서 빠진 항목 제안. 너무 길거나 비효율적이면 분리/축약 등 최적화도 제안. 없으면 초안 작성. 각 항목은 선택적으로 적용
6. skills/ 템플릿을 보고 이 프로젝트에 맞게 커스터마이징해서 설치할지 물어봐

각 단계에서 내가 선택할 수 있게 질문해줘.
한꺼번에 다 하지 말고 단계별로 확인받으면서 진행해.
```

# 추천 플러그인

`~/.claude/settings.json`의 `enabledPlugins`에 추가하면 활성화됩니다.

## 핵심 (거의 모든 프로젝트에 유용)

### superpowers
개발 방법론 스킬 묶음. 활성화하면 Claude가 자동으로 적절한 스킬을 사용합니다.

- **brainstorming**: "기능 만들어줘" → 바로 코딩 대신 설계부터 탐색
- **writing-plans**: 복잡한 작업을 단계별 계획으로 분해
- **systematic-debugging**: 버그 만나면 추측 수정 대신 체계적 분석
- **verification-before-completion**: 완료 선언 전에 실제 검증 강제

```json
"superpowers@claude-plugins-official": true
```

### commit-commands
커밋, push, PR/MR 생성을 자연어로. gone 브랜치 정리도 포함.

```json
"commit-commands@claude-plugins-official": true
```

## 추천 (프로젝트에 따라)

### context7
라이브러리 최신 문서를 실시간 조회. AI 모델의 학습 데이터에 없는 최신 API 변경사항을 보완.

```json
"context7@claude-plugins-official": true
```

### feature-dev
대규모 피처 개발 시 코드 탐색/설계/리뷰를 전문 서브에이전트에게 위임.

```json
"feature-dev@claude-plugins-official": true
```

### frontend-design (웹 프론트엔드)
프론트엔드 설계/구현 가이드. UI 컴포넌트 설계, 레이아웃, 접근성 등.

```json
"frontend-design@claude-plugins-official": true
```

### hookify
Claude Code 훅 설정을 대화형으로 도와주는 도구. 훅이 뭔지 모르는 상태에서 시작해도 됨.

```json
"hookify@claude-plugins-official": true
```

### skill-creator
스킬 작성을 가이드해주는 도구. 직접 마크다운을 쓰는 대신 대화형으로 스킬 생성.

```json
"skill-creator@claude-plugins-official": true
```

### security-guidance (웹/API 개발)
파일 수정 시 보안 취약점 패턴을 자동 감지하고 경고. XSS, command injection, eval, innerHTML, pickle 등 9종.

```json
"security-guidance@claude-plugins-official": true
```

### 언어별 LSP (해당하는 것만 선택)

| 언어 | 플러그인 | 기능 |
|------|----------|------|
| C++ | `clangd-lsp` | LSP 진단, 심볼 조회 |
| TypeScript/JS | `typescript-lsp` | 타입 체크, 자동완성 |
| Python | `pyright-lsp` | 타입 검사, 정적 분석 |
| Go | `gopls-lsp` | Go LSP 연동 |
| Rust | `rust-analyzer-lsp` | Rust LSP 연동 |
| C# | `csharp-lsp` | C# LSP 연동 |
| Java | `jdtls-lsp` | Java LSP 연동 |
| Kotlin | `kotlin-lsp` | Kotlin LSP 연동 |
| Swift | `swift-lsp` | Swift LSP 연동 |
| PHP | `php-lsp` | PHP LSP 연동 |
| Lua | `lua-lsp` | Lua LSP 연동 |

Setup Prompt 사용 시 Claude가 프로젝트 언어를 파악해서 적합한 것을 추천합니다.

## 설정 예시

```json
{
  "enabledPlugins": {
    "superpowers@claude-plugins-official": true,
    "commit-commands@claude-plugins-official": true,
    "context7@claude-plugins-official": true,
    "feature-dev@claude-plugins-official": true
  }
}
```

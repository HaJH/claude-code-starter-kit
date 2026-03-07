# 권한 설정 가이드

`~/.claude/settings.json`의 `permissions.allow`에 추가하면 해당 도구 사용 시 확인 팝업 없이 자동 허용됩니다.
설정은 즉시 반영되며, 모든 세션에 영구 적용됩니다.

## 기본 도구

매번 확인받을 필요 없는 읽기/편집 도구들.

| 권한 | 설명 |
|------|------|
| `Read` | 모든 파일 읽기 |
| `Edit` | 모든 파일 편집 |
| `Write` | 새 파일 생성 |
| `Grep` | 파일 내용 검색 |
| `Glob` | 파일명 패턴 검색 |

> **참고**: Edit/Write가 부담스러우면 확장자별로 제한 가능: `Edit(*.cpp)`, `Write(*.md)` 등.

## Git (읽기/로컬 작업)

로컬에서만 동작하고 되돌릴 수 있는 안전한 명령어들.

```
Bash(git log:*)
Bash(git diff:*)
Bash(git show:*)
Bash(git status:*)
Bash(git branch:*)
Bash(git checkout:*)
Bash(git stash:*)
Bash(git tag:*)
Bash(git add:*)
Bash(git commit:*)
Bash(git fetch:*)
Bash(git pull:*)
Bash(git worktree:*)
Bash(git submodule:*)
Bash(git -C:*)
```

> `git -C`는 `cd && git` 패턴 대신 사용. `cd` 패턴은 매번 보안 프롬프트를 트리거하므로 `-C <path>`로 대체.

## Git (확인 권장)

리모트에 영향을 주거나 되돌리기 어려운 명령어. 허용하지 않는 것을 권장.

```
Bash(git push:*)       # 리모트에 영향
Bash(git reset:*)      # 파괴적
Bash(git merge:*)      # 의도치 않은 머지 방지
```

## Git 호스팅 CLI

PR/MR 등 외부 서비스와 상호작용하는 명령어. 읽기와 쓰기를 분리하는 것을 권장.

### GitHub (`gh`)
```
Bash(gh pr list:*)     # 허용 (읽기)
Bash(gh pr view:*)     # 허용 (읽기)
Bash(gh pr create:*)   # 허용 (생성은 닫으면 그만)
Bash(gh pr merge:*)    # 확인 권장 (되돌리기 어려움)
```

### GitLab (`glab`)
```
Bash(glab mr list:*)   # 허용 (읽기)
Bash(glab mr view:*)   # 허용 (읽기)
Bash(glab mr create:*) # 허용 (생성은 닫으면 그만)
Bash(glab mr merge:*)  # 확인 권장 (되돌리기 어려움)
```

## 기타 유틸리티

```
Bash(code:*)           # VS Code 열기
Bash(where.exe:*)      # 실행파일 위치 조회 (Windows)
Bash(which:*)          # 실행파일 위치 조회 (Linux/Mac)
Bash(chcp:*)           # 코드페이지 변경 (Windows)
WebFetch               # URL로 웹 페이지 조회
WebSearch              # 키워드로 웹 검색
```

> **WebFetch**: 특정 도메인만 허용하려면 `WebFetch(domain:example.com)` 형식 사용.

## 설정 예시

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Edit",
      "Write",
      "Grep",
      "Glob",
      "Bash(git log:*)",
      "Bash(git diff:*)",
      "Bash(git show:*)",
      "Bash(git status:*)",
      "Bash(git branch:*)",
      "Bash(git checkout:*)",
      "Bash(git stash:*)",
      "Bash(git tag:*)",
      "Bash(git add:*)",
      "Bash(git commit:*)",
      "Bash(git fetch:*)",
      "Bash(git pull:*)",
      "Bash(git worktree:*)",
      "Bash(git submodule:*)",
      "Bash(git -C:*)",
      "Bash(code:*)",
      "WebFetch",
      "WebSearch"
    ]
  }
}
```

Setup Prompt 사용 시 Claude가 프로젝트 환경(Git 호스팅, 사용 도구 등)에 맞게 적합한 권한을 추천합니다.

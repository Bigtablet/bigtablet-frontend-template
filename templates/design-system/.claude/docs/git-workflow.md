# Git Workflow Guide

Git 컨벤션, 브랜치 전략, PR 워크플로우 가이드입니다.

## Commit Message Format

```
label: message

Co-Authored-By: Claude <noreply@anthropic.com>
```

- 라벨을 앞에, 커밋 내용을 뒤에 작성
- 모두 소문자 사용, 필요시 camelCase 허용
- **메시지는 반드시 영문으로 작성**
- 어디서 무엇을 어떻게 했는지 알 수 있도록 작성
  - 예) 로그인/회원가입 같은 인증 도메인 개발 → `feat: add auth service`

## Co-Authored-By 규칙

- Claude와 함께 작업한 모든 커밋에는 `Co-Authored-By: Claude <noreply@anthropic.com>` 트레일러를 추가합니다
- 커밋 메시지 본문과 트레일러 사이에는 빈 줄을 하나 추가합니다

## Commit Labels

| Label | Description |
| --- | --- |
| `feat` | 추가 기능 개발 / 새로운 코드 추가 |
| `fix` | 기능/코드 수정 |
| `bug` | 버그/에러 수정 |
| `merge` | 브랜치 병합 |
| `deploy` | 프로젝트 배포 / 관련 문서 작업 |
| `docs` | 문서 추가/수정 |
| `delete` | 코드/파일/문서 삭제 |
| `note` | 주석 추가/제거 |
| `style` | 코드 스타일/구조 수정 |
| `config` | 기초 설정 파일 / 의존성 / 라이브러리 관련 버전이나 파일 수정 |
| `refactor` | 동작 변화 없는 구조 개선 |
| `etc` | 기타 위에 해당하지 않는 경우 |
| `tada` | 프로젝트 생성 |

## Branch Naming

```
label/domain
```

- 라벨을 앞에, 작업 도메인을 뒤에 작성
- 예) 인증 도메인 코드 수정 → `fix/auth`, `feat/member-table`

## Branch Merge Rules

- 병합 시 반드시 코드 리뷰어가 approve 후 브랜치 생성자가 병합
- Approve가 내려지기 전에 해당 Pull Request는 병합하지 않음
- 병합 커밋 메시지: `merge: branch-name`
  - 예) fix/auth 브랜치 병합 → `merge: fix/auth`
- Develop → Main 배포: `merge: release [version]`

## Pull Request

- 반드시 이슈를 생성하고 이와 연결한 뒤에 PR 생성
- **PR 제목은 해당 PR이 생성된 브랜치와 동일**
- PR 본문은 한글로 작성

## Review

- Pull Request를 열었다면 반드시 팀원에게 Review를 요청
- 요청을 받은 팀원은 Review 후 Approve 혹은 Comment 등으로 코드 리뷰를 성실히 수행
- Approve가 내려지기 전에 해당 Pull Request는 병합하지 않음
- 리뷰 코멘트에는 **각각 답글로 응대**하고, 반영이 끝난 스레드는 **resolve** 처리

### 리뷰어 멘션 / 요청

```bash
# 리뷰어 지정
gh pr edit <PR번호> --add-reviewer 깃헙아이디1,깃헙아이디2

# 코멘트로 멘션 (일반 코멘트)
gh pr comment <PR번호> --body "@깃헙아이디 리뷰 부탁드립니다 🙏"
```

### 리뷰 코멘트 답글

인라인 리뷰 코멘트 답글은 `gh api`로 단다 (gh CLI 전용 명령 없음). `{owner}/{repo}`는 실제 값으로 치환.

```bash
# 1) 리뷰 코멘트 목록 + id 확인
gh api repos/{owner}/{repo}/pulls/<PR번호>/comments \
  --jq '.[] | {id, path, line, body: .body[0:60]}'

# 2) 특정 코멘트에 답글 (해당 스레드로 연결)
gh api repos/{owner}/{repo}/pulls/<PR번호>/comments/<코멘트id>/replies \
  -f body="반영했습니다. 감사합니다 🙏"

# PR 전체에 대한 일반 코멘트는 gh pr comment 사용
gh pr comment <PR번호> --body "리뷰 반영 완료했습니다"
```

### 리뷰 스레드 resolve

스레드 resolve는 GraphQL `resolveReviewThread` 뮤테이션을 사용한다 (REST 미지원).

```bash
# 1) 미해결 스레드 id 조회
gh api graphql -f query='
  query($owner:String!,$repo:String!,$num:Int!){
    repository(owner:$owner,name:$repo){
      pullRequest(number:$num){
        reviewThreads(first:100){
          nodes{ id isResolved comments(first:1){ nodes{ path body } } }
        }
      }
    }
  }' -f owner=<owner> -f repo=<repo> -F num=<PR번호> \
  --jq '.data.repository.pullRequest.reviewThreads.nodes[]
        | select(.isResolved|not)
        | {id, path: .comments.nodes[0].path}'

# 2) 스레드 resolve (위에서 얻은 node id 사용)
gh api graphql -f query='
  mutation($id:ID!){ resolveReviewThread(input:{threadId:$id}){ thread{ isResolved } } }' \
  -f id=<스레드id>
```

> **답글 → (필요 시 수정·푸시) → resolve** 순서를 지킨다. 리뷰어가 무엇이 반영됐는지 추적할 수 있도록, 답글 없이 임의로 resolve 하지 않는다.

## Claude Workflow

사용자가 기능 개발이나 수정을 요청하면 아래 워크플로우를 따릅니다.

### 1. Issue 생성

기능 단위로 Issue를 생성합니다. Issue 본문은 한글로 작성합니다.

```bash
gh issue create --title "브랜치명" --body "$(cat <<'EOF'
## 제목
제목제목제목

## 작업한 내용
- [ ] 작업1
- [ ] 작업2

## 전달할 추가 이슈
- 이슈1 (없으면 "없음")
EOF
)"
```

### 2. Branch 생성

```bash
git checkout -b feat/domain-name
```

### 3. 구현

- 스타일은 템플릿 방식 준수 - design-system: CSS Modules(`style.module.scss`) + 토큰(`@bigtablet/design-system/scss/token`) / shadcn: Tailwind CSS v4 + `cn()`
- Feature-Sliced Design 아키텍처 준수

### 4. Commit

커밋 메시지는 **반드시 영문**으로 작성합니다.

```bash
git add -A && git commit -m "$(cat <<'EOF'
feat: add feature description

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```

### 5. PR 생성

- **Base branch**: `develop` (main 아님!)
- **PR title**: 브랜치 이름과 동일
- **PR body**: 한글로 작성

```bash
gh pr create --base develop --title "feat/domain-name" --body "$(cat <<'EOF'
## 제목
feat/domain-name

## 작업한 내용
- [x] 작업1
- [x] 작업2
- [x] 작업3

## 전달할 추가 이슈
- 이슈1 (없으면 "없음")

closes #이슈번호
EOF
)"
```

### 6. Review 응대

리뷰 코멘트가 달리면 각 코멘트에 답글을 달고, 반영이 끝난 스레드는 resolve 한다. (명령은 위 [Review](#review) 섹션 참고)

- **수정이 필요한 코멘트**: 코드 수정 → 커밋·푸시 → 해당 코멘트에 답글(`반영했습니다`) → 스레드 resolve
- **반영하지 않을 코멘트**: 이유를 답글로 남기고 리뷰어 판단을 기다린다 (임의 resolve 금지)
- **Approve 전에는 머지하지 않는다** — Approve 후 브랜치 생성자가 머지

### 7. Release PR 생성 (develop → main 배포 시)

- **Base branch**: `main`
- **PR title**: `release/v버전` 형식
- **PR body**: 해당 릴리즈에 포함된 작업 목록

```bash
gh pr create --base main --title "release/v1.0.0" --body "$(cat <<'EOF'
## 제목
release/v1.0.0

## 작업한 내용
- [x] feat/domain-name-1
- [x] fix/bug-name-2

## 전달할 추가 이슈
- 없음
EOF
)"
```

## Issue / PR 템플릿 (필수)

> **⚠️ Issue와 PR 본문은 반드시 아래 템플릿을 사용해야 합니다. 자의적으로 섹션을 변경하거나 추가하지 마세요.**

```
## 제목
제목제목제목

## 작업한 내용
- [ ] 작업1
- [ ] 작업2

## 전달할 추가 이슈
- 이슈1 (없으면 "없음")
```

- **Issue**: `작업한 내용`은 `- [ ]` (미완료 체크박스)
- **PR**: `작업한 내용`은 `- [x]` (완료 체크박스)
- **제목 섹션**: Issue는 작업 설명, PR은 브랜치명
- `## 개요`, `## 변경사항`, `## 관련 파일` 등 **다른 형식 사용 금지**

## Important Notes

- PR은 항상 `develop` 브랜치를 타겟으로 생성
- Issue와 PR 본문은 한글로 작성
- **커밋 메시지는 반드시 영문 소문자 사용**
- Approve 없이 병합 금지
- 리뷰 코멘트는 답글로 응대 후 반영 완료 스레드만 resolve (임의 resolve 금지)
- Approve 전에는 머지하지 않음 (브랜치 생성자가 Approve 후 머지)

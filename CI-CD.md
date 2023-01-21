## 주요 툴
- Vercel
- Github Action

## testing 툴
- cypress(E2E) => 로컬에서 실행하기로 결정

## branch protection rule
1. 각자 개인 브랜치에서 작업.
2. `production` 로컬 브랜치로 이동
3. `git fetch` 후, 변경 사항 있으면 update.
4. 본인 개인 브랜치로 이동.
5. `git merge production`
4. 본인 원격 브랜치에 `push`(여기서 preview deploy 및 e2e test진행)
5. 문제 없으면 PR 올리기
6. PR올린 본인 제외 다른 한 사람이 확인 후 승인하면 merge(여기서 production deploy)
7. merge 후, 본인 브랜치 삭제


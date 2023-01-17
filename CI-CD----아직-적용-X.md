## 주요 툴
- Vercel
- Github Action

## testing 툴
- cypress(E2E)

## branch protection rule
1. 각자 개인 브랜치에서 작업.
2. `git fetch origin production`으로 변경사항 확인
3. 변경사항 있을 경우 충돌 해결하여 `merge`
4. 본인 원격 브랜치에 `push`(여기서 preview deploy 및 e2e test진행)
5. 문제 없으면 PR 올리기
6. PR올린 본인 제외 다른 한 사람이 확인 후 승인하면 merge(여기서 production deploy)
7. merge 후, 본인 브랜치 삭제


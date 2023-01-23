## 주요 툴

---- 계획 ----
### Vercel 
### Github Action(E2E, preview, production deploy 자동화)
------------
---- 수정 ----
> ### Vercel
> - organization repo의 경우, team계정(2주간 무료) 사용 강제. 개인 레포로 fork하여 배포하기로 결정
<br>

> ### Github Action
> - 개인 브랜치로 Fork하게 되어 자동화를 구축할 경우 과정이 더 번거로워짐(E2E는 각자 로컬 진행)
> - 추후 여유가 된다면 jest를 이용한 unit test 자동화
--------------

<br><br>

## testing 툴
- cypress(E2E) => 로컬에서 실행하기로 결정
- jest => 추후에 여유가 되면 적용 후, 테스팅 자동화

<br><br>

## branch protection rule
1. 각자 개인 브랜치에서 작업.
2. `production` 로컬 브랜치로 이동
3. `git fetch` 후, 변경 사항 있으면 update.
4. 본인 개인 브랜치로 이동.
5. `git merge production`
4. 본인 원격 브랜치에 `push`
5. 문제 없으면 PR 올리기
6. PR올린 본인 제외 다른 한 사람이 확인 후 승인하면 merge(여기서 production deploy)
7. merge 후, 본인 브랜치 삭제


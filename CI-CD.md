## 주요 툴

### Vercel 
### Github Action(E2E, preview, production deploy 자동화)


<br><br>

## testing 툴
- cypress(E2E) => 로컬에서 실행하기로 결정, 원한다면 preview deploy에서 자동테스팅 가능.

<br><br>

## Production URL
https://with-pet-fe.vercel.app/

<br><br>

## Preview URL
### 규호: with-pet-fe-cgh123198-with-pet-prod.vercel.app<br>
### 다솜: with-pet-fe-git-fork-datoybi-<em>[A]-[B]</em>-with-pet-prod.vercel.app
- [A]-[B]의 경우, 브랜치 명을 feat/hospital로 정하고 commit했을 경우 [A]는 `feat`, [B]는 `hospital`이 들어감.

<br><br>

## github flow
1. 각자 개인 브랜치에서 작업.
2. `production` 로컬 브랜치로 이동
3. `git fetch` 후, 변경 사항 있으면 update.
4. 본인 개인 브랜치로 이동.
5. `git merge production`
4. 본인 원격 브랜치에 `push`
5. 문제 없으면 PR 올리기
6. merge 후, 본인 브랜치 삭제


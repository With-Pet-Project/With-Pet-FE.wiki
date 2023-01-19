## 1. Commit Message Structure

```
type: subject(required)

body: description(optional)

footer: (optional)
```
### 1) subject
- 50자 이하, 마침표 X

### 2) body
- 72자 이하, 설명이 필요한 경우에만 작성. 코드 변경의 이유를 명확히 할수록 Good.
- `무엇`을 `왜`하는지

### 3) footer
- `issue tracker ID`를 참조하는 사용.(선택사항)
<br><br><br><br>

## 2. Commit Type
- Feat: 새로운 기능 추가
- Fix: 버그 수정
- Docs: 문서 수정
- Style: 코드 포맷팅, 세미콜론 누락, 코드 변경 없음 등
- Refactor: 코드 리팩토링
- Test: 테스트 추가, 리팩터링 테스트 
- Chore: 빌드 작업, 패키지 관리자 구성 등 업데이트<br>
(...뭔가 더 필요한 경우 추가해주세요...)

예) Fix: 버그 수정

<br><br><br><br>
## 3. commit message template파일
프로젝트 루트 디렉토리에 template 파일 넣어놨습니다.<br> 
`파일명: git-commit-template.txt`

터미널에 `git config commit.template [프로젝트 경로]/git-commit-template.txt`입력하시면 사용 가능.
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

## 2. Commit Type(수정 - imoji 추가)
- Feat(:gift:)            : 새로운 기능 추가
- Fix(:bug:)              : 버그 수정
- Docs(:memo:)		  : 문서 수정
- Style(:art:)	          : 코드 포맷팅, 세미콜론 누락, 코드 변경 없음 등
- Refactor(:hammer:)	  : 코드 리팩토링
- Test(:white_check_mark:): 테스트 추가, 리팩토링 테스트
- Chore(:recycle:)	  : 빌드 작업, 패키지 관리자 구성 등 업데이트<br>
(...뭔가 더 필요한 경우 추가해주세요...)

예) 아래 예시 중에 어떤 형식이 나은지 알려주세요. 더 나은 형식이 있다면 제안해주세요.
 > 1. :bug:Fix: 버그 수정 
 > 2. Fix(:bug:): 버그 수정
 > 3. Fix: 버그 수정 :bug:
 > 4. :bug: 버그 수정

<br/><br/>

---

# 다솜
- Chore(:gear:)	  : 빌드 작업, 패키지 관리자 구성 등 업데이트 

chore 이모지만 이렇게 가는게 어떨까요.?<br>
그리고 다른 분들 보니까 보통 사용하는 게<br> 

> :bug: Fix: 버그 수정 <br>

이런식으로 사용하는게 일반적인것 같아요!

---

<br><br><br><br>
## 3. commit message template파일
프로젝트 루트 디렉토리에 template 파일 넣어놨습니다.<br> 
`파일명: git-commit-template.txt`

터미널에 `git config commit.template [프로젝트 경로]/git-commit-template.txt`입력하시면 사용 가능.

```
# <type>: <subject>
# 50자 이내
# 제목 끝에 마침표 금지




########################
# <body Message>
# 72자 이내(추가 설명)




############################
# <footer>
# Issue Tracker ID(Optional)




################################
#	Feat(:gift:)            : 새로운 기능 추가
#	Fix(:bug:)              : 버그 수정
#	Docs(:memo:)		    : 문서 수정
#	Style(:art:)	        : 코드 포맷팅, 세미콜론 누락, 코드 변경 없음 등
#	Refactor(:hammer:)	    : 코드 리팩토링
#	Test(:white_check_mark:): 테스트 추가, 리팩토링 테스트
#	Chore(:recycle:)	    : 빌드 작업, 패키지 관리자 구성 등 업데이트
#################################
```
# Git Convention 

## 1. Structure

기본적으로 커밋 메세지는 아래와 같이 제목/본문/꼬리말로 구성합니다.

```
type: subject

body

footer
```


## 2.  Type

- **feat:** 새로운 기능 추가
- **fix:** 버그 수정
- **docs:** 문서 수정
- **style:** 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- **refactor:** 코드 리펙토링
- **test:** 테스트코드, 리펙토링 테스트 코드 추가
- **chore:** 빌드 업무 수정, 패키지 매니저 수정

## (선택사항)

개인적으로.. 저는 이모지를 넣는게 명시적이고 귀엽다(?)고 느껴져서 넣는걸 좋아하는데 어떠신가요? 

[재엽님의 커밋 메세지](https://github.com/JaeYeopHan/gatsby-starter-bee/blob/master/CONTRIBUTING.md)

[더 많은 커밋 메세지와 이모지](https://gist.github.com/parmentf/035de27d6ed1dce0b36a)

두 사이트 참고해서 저희 Type에 맞는 이모지만 추려보는게 어떨지 의견 내봅니다


## 3. Subject

- 제목은 50자를 넘기지 않고, 대문자로 작성하고 마침표를 붙이지 않습니다.
- 구문으로 작성합니다.
    
    ```
    fix: 인증 메소드 고쳤다 (x)
    fix: 인증 메소드 수정 (o)
    ```
    

## 4. Body

- 선택사항이기 때문에 모든 커밋에 작성할 필요는 없습니다.
- 부연 설명이 필요하거나 커밋의 이유를 설명할 경우 작성합니다.
- 어떻게 변경했는지 보다 무엇을 왜 변경했는지 작성합니다.
- 평서문으로 작성합니다.
- 72자를 넘기지 않고 제목과 한칸을 띄워 작성합니다.


## 5. Footer

- 선택사항이기 때문에 모든 커밋에 작성할 필요는 없습니다.
- issue tracker id를 작성할 때 사용합니다.

---

### Resource

[https://doublesprogramming.tistory.com/256](https://doublesprogramming.tistory.com/256)

[https://udacity.github.io/git-styleguide/](https://udacity.github.io/git-styleguide/)

[https://meetup.nhncloud.com/posts/106](https://meetup.nhncloud.com/posts/106)
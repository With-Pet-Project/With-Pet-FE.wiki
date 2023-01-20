## React Project Architecture
```
└── src
    ├── components    //ui 관련 로직
    │    ├── auth     
    │    ├── common   //carousel, header, footer....공통으로 사용되는 컴포넌트들(합성하여 재사용)
    │    └── profile     
    ├── container    
    ├── route        //라우팅 정보를 App.js에 적지 않고 분리
    ├── pages        
    ├── modules      //actions, reducers, sagas 폴더를 두고 하위에서 state(auth, loading...등등)로 추가 분리
    ├── lib
    │    ├── APIs       //API함수들
    │    ├── assets     //다솜님과 동일
    │    ├── DummyData  //server와 data 연동 전에 넣어볼 sample data
    │    └── styles     //반응형 웹 등 css 관련 공통적으로 관리할 정보들 ex)반응형 웹 768px, 992px, 1200px
    ├── App.js
    └── index.js
```

<br>
<br>

## components
페이지 별로 폴더를 나누고 그 안에서 layout 별로 하위 폴더를 두었습니다.(UI 관련 상태관리)<br>
예) `landing`페이지의 경우 `landing`폴더를 두고 그 밑에 하위폴더로 `landingNav, landingSection...`이런 식으로 분리했습니다.


<br>

## container
비지니스 로직을 구현한 컴포넌트들

<br>

## pages
`components`와 `container`에서 구현한 컴포넌트들을 조합하여 하나의 페이지를 구성하는 단계

<br><br>

## 제 생각
다솜님과 저의 파일 구조가 크게 다르지 않은 것 같습니다. 다만, `react-query`의 경우 `query key`관리를 위해 파일구조가 조금은 변경되어야 할 것 같습니다. <br>

찾아보니 `react-query`를 적용할 경우 `key`를 한 곳에서 관리 하는 방법 기능별로 `queries.js`파일을 만들어 관리하는 방법 등이 있는 것 같습니다.

1. [key를 한 곳에서 관리하는 방법](https://tanstack.com/query/v4/docs/react/community/lukemorales-query-key-factory)
2. [queries.js로 분리](https://itchallenger.tistory.com/693)
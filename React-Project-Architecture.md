## React Project Architecture
```
└── src
    ├── components    //ui 관련 로직
    │    ├── auth     //login, register
    │    ├── common   //carousel, header, footer....공통으로 사용되는 컴포넌트들(합성하여 재사용)
    │    └── profile     
    ├── container    //redux 및 비지니스 로직들을 구현. `components`내에 있는 컴포넌트들의 부모
    ├── route        //라우팅 정보를 App.js에 적지 않고 분리
    ├── pages        //`container`와 `components`에서 구현한 컴포넌트들을 합쳐서 페이지 구성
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

## 개인적인 생각
다솜님과 저의 디렉토리 구조가 큰 차이는 없는 것 같습니다. <br>
다만, react-query를 사용하기에 `query key` 관리를 고려해서 조금씩 변경이 필요할 것 같습니다. <br>
우선은 제가 다솜님이 올려주신 디렉토리 구조를 참고해서 폴더들을 구성해보고 추후에 변경이 필요하다고 느껴지는 부분들은 상의해서 고쳐나가면 될 것 같은데 어떠신가요?(아래에 comment 달아주시면 감사하겠습니다.)

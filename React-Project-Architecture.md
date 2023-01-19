# React Project Architecture
<br/>


```
└── src
    ├── assets
    ├── components
    ├── hooks
    ├── pages
    ├── services
    ├── utils
    └── App.js
    ├── index.js
```


## assets

- 로고, 글꼴, 이미지 및 favicon과 같은 프로젝트의 모든 정적 파일

## components

저같은 경우에는 보통 이런식으로 짰었어요

```
└── components
    ├── layout 
    │    ├── Footer.js
    │    └── Header.js
    ├── ui 
    │    ├── Card.js	
    │    └── Table.js		
    │
    └──  ... // 기능 세분화 한 컴포넌트
```
### layout
+ footer, header와 같은 레이아웃 구성요소

### ui
+ 합성해서 재사용할 컴포넌트
<br/>
나머지는 기능별로 세분화해서 폴더로 묶었어요! 

규호님은 어떤 방식으로 구현하시나요?

## hooks

- 커스텀 훅

## pages

- 페이지 관련 코드
- 개발해 나가며 세분화 하기
    
    ```
    └── pages
        ├── Home
        └── Login
    ```
    

## services

- API 관련(fetch, axios) 비즈니스 로직

## utils

- 재사용 가능한 자바스크립트 함수
- 로직과 관련 없는 순수 함수
- 예 : 정규식 조건, 데이터 서식


<br/>

## Reference

[https://reactjs.org/docs/faq-structure.html](https://reactjs.org/docs/faq-structure.html)

[https://blog.webdevsimplified.com/2022-07/react-folder-structure/](https://blog.webdevsimplified.com/2022-07/react-folder-structure/)
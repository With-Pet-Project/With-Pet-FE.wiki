따로 React Query key naming에 대한 명세가 있진 않은 것 같아서 key도 변수니까 변수이름을 잘 짓는 방법으로 생각해보았습니다.

컨벤션이 있다 해도 키가 겹칠 수 있어서 이점은 나중에 구현 할 때 문서화 해둬도 좋을 것 같아요.

## 1. Camel Case

카멜 케이스를 지향합니다.

```jsx
useQuery('somethingSpecial', ...) // queryKey === ['somethingSpecial']
```

## 2. Variable

의미없는 이름 사용하지 말기

```jsx
// bad
const value = 'Robin';
const val = 'Robin';

// good
const firstName = 'Robin';
```

구체적인 의미를 부여하기

```jsx
const time // bad
const currentTime // good

const data // bad 
const addressData // good
```

## 2. Array

- 배열 이름에 복수 표현하기
- 구체적인 의미를 부여하기

```jsx
const fruit = ['apple', 'banana', 'cucumber']; // bad 
const fruitArr = ['apple', 'banana', 'cucumber']; // okay
const fruits = ['apple', 'banana', 'cucumber']; // good

// great
const fruitNames = ['apple', 'banana', 'cucumber'];
const fruits = [
  { name: 'apple', genus: 'malus' },
  { name: 'banana', genus: 'musa' },
  { name: 'cucumber', genus: 'cucumis' },
];
```
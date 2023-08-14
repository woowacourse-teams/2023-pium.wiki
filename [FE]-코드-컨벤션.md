## 기본

절대 경로의 import 순서는 prettier를 이용해 조정한다.
css는 stylelint를 이용해 통일된 구성을 갖게 한다

## Component

### 선언 방법

화살표 함수를 이용한 표현식으로 작성합니다.

### Props

- `interface`를 사용합니다. 객체 형태의 타입은 `interface`를, 그 이외의 타입은 `type`으로 정의하기로 컨벤션을 정했습니다.
- props interface 이름의 경우, `MyComponent`의 props는 `MyComponentProps` 이런 식으로 짓습니다.
- props의 네이밍 방식은 딱히 정해 두지는 않았습니다. 다만 이름이 이해하기 어렵다고 생각되면 코드 리뷰를 통해 의견을 주고받고 있어요

### **Component with Children / Component without Children**

- 지금은 `interface MyComponentProps extends React.PropsWithChildren` 과 같은 형태로 사용하고 있습니다.
- 그 이외 사항들은 아직 논의를 하지 않았어요ㅠㅠ

### Event

- 이미 저희 팀의 Discussion에서 [[같은 주제로 논의된 적](https://github.com/woowacourse-teams/2023-pium/discussions/59)](https://github.com/woowacourse-teams/2023-pium/discussions/59)이 있었습니다.
- 이름이 잘 지어진 핸들러라면 어떤 방식을 사용하더라도 타인이 이해하기 쉬울 것이라 생각해 이 부분을 제약하는 컨벤션은 만들지 않았어요


## Hooks

### 기본 훅

```tsx
1. const [data, setUser] = useState<User | undefined>(undefined);
2. const [data, setUser] = useState<User | null>(null); 
3. const [user, setUser] = useState<User>({});
```

- 1번: `undefined`는 개발자가 사용하는 값이 아니라 자바스크립트 엔진에서 초기화할 때 사용하는 값이므로 사용을 지양하기로 했습니다.
- 아예 빈 값(`null`)과 User가 없는 값(`{}`)을 구분해야 한다면 2번, 아니면 3번을 사용합니다.
    - 예를 들어 저희 팀의 검색 창은 검색된 식물 목록의 배열을 상태로 가집니다. 이 때 검색을 아예 하지 않은 경우,  검색을 했으나 결과가 없어서 빈 배열인 경우, 검색을 해서 결과가 있는 경우라는 총 세 가지 결과가 가능하기 때문에 2번을 사용합니다.

### Ref

아직 ref를 사용하지 않았지만 사용하게 된다면 훅과 비슷하게 가지 않을까 싶어요


## 모듈

### type 관리 방식

- `src/types`에서 정의합니다. api 요청/응답 관련 타입은 `src/types/api`에서 정의합니다.
- 그 이외 부분은 아직 논의되지 않았어요

### type import/export

- 사용 중입니다.
- 런타임에서 사용되지 않는 타입을 import/export하는 것은 불필요하다고 생각되어 도입하였습니다. 가끔 까먹을 때가 있는데 코드 리뷰를 통해 고치는 중이에요

## API

### Request/Response Type

`src/types/api`에서 따로 정의하여 사용하고 있습니다.


## 빌드 설정

### loader

- 처음에는 빠르다는 장점을 살려 esbuild-loader를 사용하고자 하였습니다. 하지만 HMR을 위한 플러그인을 적용할 때 esbuild-loader에 대한 지원이 제대로 되어 있지 않았습니다.
- 따라서 최종적으로는 컴파일 단계의 타입 확인이 가능하고, tsconfig와의 연계가 가장 쉬운 ts-loader를 선택하였습니다.

### tsconfig

```js
{
  "compilerOptions": {
    "target": "ES2016", // 인터넷 익스플로러는 지원하지 않음, IE를 지원하지 않으면서 모든 브라우저 지원이 가능한 ES2016(es7)을 사용
    "module": "CommonJS", // 반환하는 모듈은 CommonJS 방식
    "jsx": "react-jsx", // JSX 컴파일을 React.createElement()가 아닌 _jsx()로 수행

    "strict": true, // strict mode family options를 한꺼번에 활성화
    "exactOptionalPropertyTypes": true, // optional 속성에 undefined를 할당하려면 optional 대신 직접 명시해야 함
    "skipLibCheck": true, // type declaration file에 대한 검사를 수행하지 않음
    "esModuleInterop": true, // 모듈 시스템 간의 호환설을 높이기 위한 옵션. 간단히 말해 CommonJS 모듈에서 import문을 사용할 수 있게 한다.

    // 코드 작성 시 사용한 절대 경로를 상대 경로로 바꾸기 위한 설정들
    "baseUrl": "src",
    "paths": {
      "types/*": ["types/*"],
      "pages/*": ["pages/*"],
      "components/*": ["components/*"],
      "contexts/*": ["contexts/*"],
      "hooks/*": ["hooks/*"],
      "utils/*": ["utils/*"],
      "assets/*": ["assets/*"],
      "constants/*": ["constants/*"]
    },
  },
  "include": ["src/**/*"]
}
```

https://www.typescriptlang.org/tsconfig 여기의 Recommended 설정을 다 같이 훑어보고 필요하겠다 싶은 것들을 켜 주었습니다. 특히 strict가 true면 자동으로 true가 되는 설정은 따로 명시하지 않아 config 파일을 간편하게 만들 수 있었습니다.

## 객체

다양한 유틸 함수를 담은 객체의 네이밍은 [airbnb 23.8번](https://github.com/airbnb/javascript#naming--PascalCase-singleton)을 참고해 function library라고 생각해서 PascalCase로 작성합니다.


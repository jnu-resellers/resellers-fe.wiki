## 1. Component

### 1.1 선언 방식

- arrow function component

### 1.2 Props

- 컴포넌트 내에 존재, interface

```tsx
interface ComponentsProps {
  ... 
}
```

## 2. Event

- 이벤트 객체에 타입을 부여한다.

```tsx
const registerCoupon = (event: ChangeEvent<HTMLInputElement>) => { /*...*/ };
```

## 3. Hooks

### 3.1 기본 훅

- 기본적으로 타입을 선언한다.
- 원시값은 자동으로 추론하므로, 객체 타입에 관해서만 한다.

```tsx
const [user, setUser] = useState<User>({});
```

## 4. Ref

```tsx
const someRef = useRef<HTMLInputElement>(null);
```

## 5.type 관리 방식

- 컴포넌트에서 사용하는 Props는 접미사 `Props`사용

```tsx
interface ComponentProps {}
```

- 용도에 따라 type 안 다른 파일에서 관리(ex. 통신 관련 타입)

### 5.1 type import/export

- type import / export 사용

## 6. ESLint

- 리액트 훅 규칙을 지키고, useEffect 등의 Hook에 올바른 의존성을 전달해주기 위해 [eslint-plugin-react-hooks](https://www.npmjs.com/package/eslint-plugin-react-hooks)을 사용한다.


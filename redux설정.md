
## 사용한 이유

- Header Component의 nav 메뉴 버튼을 클릭하면 슬라이더 컴포넌트에서 항목에 맞는 슬라이더 화면 보여주기
- Header Component와 Slider Component의 관계는 부모관계가 아닌 형제 관계이므로 react props를 쓰기가 어려움
- 1:1로 Component 연결

## store와 reducer 설정

`store.ts`

```ts
import { createStore } from "redux";

const BTN1 = "BTN1";
const BTN2 = "BTN2";
const BTN3 = "BTN3";
const BTN4 = "BTN4";
const BTN5 = "BTN5";

const Btn1 = () => ({ type: "BTN1" }); //action 생성 함수
const Btn2 = () => ({ type: "BTN2" });
const Btn3 = () => ({ type: "BTN3" });
const Btn4 = () => ({ type: "BTN4" });
const Btn5 = () => ({ type: "BTN5" });

const reducer = (state: any, action: any) => {
  // reducer
  if (state === undefined) {
    return 0;
  }
  switch (
    action.type //action
  ) {
    case BTN1:
      return 0;
    case BTN2:
      return -100;
    case BTN3:
      return -200;
    case BTN4:
      return -300;
    case BTN5:
      return -400;
    default:
      return state;
  }
};

const store = createStore(reducer); // create Store

export default store;

export const actionCreators = {
  //action 생성 함수 export
  Btn1,
  Btn2,
  Btn3,
  Btn4,
  Btn5,
};
```

## Provider 설정

`index.tsx`

```tsx
import React from "react";
import ReactDOM from "react-dom";

import App from "./App";
import { Provider } from "react-redux";
import store from "./redux/store"; //import store
ReactDOM.render(
  <React.StrictMode>
    // Provider 선언하기
    <Provider store={store}>
      <App />
    </Provider>
  </React.StrictMode>,
  document.getElementById("root")
);
```

## useSelector와 useDispatch 적용

`Header.tsx`

```tsx
import { useDispatch } from "react-redux";
import { actionCreators } from "redux/store";
const Header = () => {
  const dispatch = useDispatch();  // useDispatch 선언
  const onClickBtn1 = () => {
    dispatch(actionCreators.Btn1());  // dispatch 설정
  };
  const onClickBtn2 = () => {
    dispatch(actionCreators.Btn2());
  };
  const onClickBtn3 = () => {
    dispatch(actionCreators.Btn3());
  };
  const onClickBtn4 = () => {
    dispatch(actionCreators.Btn4());
  };
  const onClickBtn5 = () => {
    dispatch(actionCreators.Btn5());
  };


  return (
  // ...
      <S.MenuItem onClick={onClickBtn1}>AIR FORCE</S.MenuItem> //버튼 클릭시 dispatch 실행
      <S.MenuItem onClick={onClickBtn2}>JORDAN</S.MenuItem>
      <S.MenuItem onClick={onClickBtn3}>BLAZER</S.MenuItem>
      <S.MenuItem onClick={onClickBtn4}>CRATER</S.MenuItem>
      <S.MenuItem onClick={onClickBtn5}>HIPPIE</S.MenuItem>
  // ...
  );
};
```

`Slider.tsx`

```tsx
import { useSelector } from "react-redux";
import { ProductType, ProductItem, StateType } from "types";
const Slider = ({ products }: ProductType) => {
  const number = useSelector((state: StateType) => state); // useSelector 선언, redux에서 변경된 상태값을 반환
  return (
    <S.Slider>
      <S.SliderWrapper widthSize={number}>
      // style component props로 넘김
    // ...
    </S.Slider>
  )
}

```

`Slider.ts`

```ts
export const SliderWrapper = styled.div<{ widthSize: number }>`
  display: flex;
  width: 500vw;
  transition: all 1.5s ease-in-out;
  transform: translateX(0vw);
  transform: translateX(${(props) => props.widthSize}vw);
`;
```

useSelector값을 style Component props의 widthSize로 가져옴



## react-redux의 connect 적용

`Header.ts`
```ts
import React from "react";
import logo from "assets/img/sneakers.png";
import search from "assets/img/search.png";
import * as S from "Style/Header";
import { useDispatch, connect } from "react-redux";
import { actionCreators } from "redux/store";
import { IBtn } from "types";
const Header = ({ Btn1, Btn2, Btn3, Btn4, Btn5 }: IBtn) => {
  return (
         // ...
          <S.MenuItem onClick={Btn1}>AIR FORCE</S.MenuItem>
          <S.MenuItem onClick={Btn2}>JORDAN</S.MenuItem>
          <S.MenuItem onClick={Btn3}>BLAZER</S.MenuItem>
          <S.MenuItem onClick={Btn4}>CRATER</S.MenuItem>
          <S.MenuItem onClick={Btn5}>HIPPIE</S.MenuItem>
        // ...
  );
};

export default connect(null, actionCreators)(Header);

```

`Slider.ts`

```ts
import { useSelector } from "react-redux";
import { ProductType, ProductItem } from "types";
const Slider = ({ number, products }: any) => {
  return (
    <S.Slider>
      <S.SliderWrapper widthSize={number}>
      // style component props로 넘김
    // ...
    </S.Slider>
  )
}

export default connect((state: StateType, { products }: ProductType) => {
  return { number: state.number, products };
}, null)(Slider);
```

> connect에서 { products }: ProductType이 부모 컴포넌트에서 props로 넘어 오는 부분인데 이것을 선언하지 않아 에러가 발생
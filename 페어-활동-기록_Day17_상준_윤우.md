# ✂️ 분배된 이슈

- 로그인 모달창 띄우기(#41)
- 로그인 모달창 닫기(#46)
- 네이버 소셜 로그인(#45)

# 🚩 구현 목표

- 로그인 모달창과 관련된 UI 레이아웃 생성하기
- 밀도에 사용자가 로그인할 수 있는 기능 구현하기

# 🍀 세부 목표

구현할 구체적인 내용을 체크리스트로 작성합니다.

# 🖥️ 구현 내용

## ModalFilter 혹은 X를 클릭 시 로그인 모달창 닫히는 기능

- ModalFilter 컴포넌트에서 현재 열려있는 모든 모달 닫히게 할지 특정 모달을 닫게하는 콜백 함수를 보낼지 고민하다가 콜백함수를 보내주는 식으로 구현 → 이후 어떻게 할지 더 고민해봐야할듯

## Naver OAuth2를 passport의 passport-naver-v2 전략을 통해 로그인 성공

![스크린샷 2022-11-29 오후 7.38.37.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e3db32ef-d730-40f2-a134-8c8693646b65/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-11-29_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_7.38.37.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221203T081947Z&X-Amz-Expires=86400&X-Amz-Signature=9f4bb231bf25dae524bf6c7543946e479b4abcabcb93084979e658af7de8b82b&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-11-29%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%25207.38.37.png%22&x-id=GetObject)

# 📖 학습 내용

새롭게 알게 된 내용을 서술합니다. 길거나 깊은 내용은 따로 페이지를 생성하여 작성합니다.

h2 단락으로 나눕니다.

# 🩺 의사결정

논의가 필요한 내용을 서술합니다.

h2 단락으로 나눕니다.

# 🚧 Trouble Shooting

## **dangerouslySetInnerHTML**를 통해 문자열을 HTML로 출력하기

```tsx
export const createNaverLoginSvg = () => {
  return `<svg>...</svg>`;
};
```

- 다음과 같이 svg를 문자열로 사용하려고 했지만 HTML이 아닌 문자열 그대로 출력이 되는 문제 발생
- dangerouslySetInnerHTML은 React에서 innerHTML을 사용할 수 있게 할 수 있게 해줌

```tsx
<NaverLoginBtn dangerouslySetInnerHTML={{ __html: createNaverLoginSvg()}}></NaverLoginBtn>
```

- [참고 자료](https://reactjs.org/docs/dom-elements.html#dangerouslysetinnerhtml)

## 바로 이전 커밋 내역 바꾸는 방법

- git commit --amend
- [참고 자료](https://xtring-dev.tistory.com/entry/Git-%EC%9D%B4%EB%AF%B8-commit%ED%95%9C-%EB%A9%94%EC%84%B8%EC%A7%80-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0-%EB%B0%94%EB%A1%9C-%EC%9D%B4%EC%A0%84%EA%B7%B8-%EC%A0%84%EB%A6%AC%EB%AA%A8%ED%8A%B8-commit)

## Unknown authentication strategy ‘naver’

![스크린샷 2022-11-29 오후 6.50.51.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e5d84c5c-5ae6-4345-9038-763c5d87c51e/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-11-29_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_6.50.51.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221203T081855Z&X-Amz-Expires=86400&X-Amz-Signature=c210ba57d40700e19ea546ac85bd3389bfea6ea8beb97afea274afa4edab9aec&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-11-29%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%25206.50.51.png%22&x-id=GetObject)

- 원인: strategy 자체를 만들기만 하고, 실행은 하지 않아서 생기는 오류이다.
- app.ts에서 /passport/index.ts를 실행시켜주어 해결

## CORS 에러

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/258400f3-50a9-4cf8-915e-fd0d01ca8ca9/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221203T081841Z&X-Amz-Expires=86400&X-Amz-Signature=ee045f450e7aa8cef478339c9f385aed904b0693de0db1db0fd46089e19caddd&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22Untitled.png%22&x-id=GetObject)

- client에서 axios를 통해 Naver OAuth2를 접근할 경우 cors 에러가 발생
- 이전 미션에서 a태그의 href에 로그인하는 주소 담아 보내서 해결
- [https://gomgomkim.tistory.com/9](https://gomgomkim.tistory.com/9) → Link와 a href의 차이

## 네이버 페이지에서 ‘페이지가 존재하지 않습니다’ 에러

- .env 파일에 NAVER_CLIENT_ID에 세미콜론이 붙어있어서 생기는 에러 → 세미콜론을 제거해서 에러를 해결함

## session 관련 에러 → 2번 나옴

- **passport.authenticate()** 메서드에서 session 속성을 false로 설정해서 에러를 해결함 → 사실 근본적으로 해결하는 게 아니라, 세션을 안쓰게끔 문제를 회피함 → 차후 시간이 남으면 세션을 이용해서 구현해야 될 것 같다.

## User 객체의 타입 설정이 지정되지 않아 에러가 나는 문제

- 해결하는 방법: 타입을 직접 지정해 주어야 한다. → [[https://techbless.github.io/2020/04/07/TypeScript에서-Passport이용시-req-user-타입-문제-해결하기/](https://techbless.github.io/2020/04/07/TypeScript%EC%97%90%EC%84%9C-Passport%EC%9D%B4%EC%9A%A9%EC%8B%9C-req-user-%ED%83%80%EC%9E%85-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0/)](https://techbless.github.io/2020/04/07/TypeScript%EC%97%90%EC%84%9C-Passport%EC%9D%B4%EC%9A%A9%EC%8B%9C-req-user-%ED%83%80%EC%9E%85-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0/)

## 데이터를 DB에서 가져올 때, 여러 번 가져오는 에러 + 새롭게 갱신되는 에러

![스크린샷 2022-11-29 오후 10.46.49.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/73cc7e56-9c2e-41a6-8fc2-392afcea018a/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-11-29_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.46.49.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221203T081826Z&X-Amz-Expires=86400&X-Amz-Signature=d591f36df51f670e5f107eb3a75967a4cbf8279da56575d6a751a9e490052269&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-11-29%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%252010.46.49.png%22&x-id=GetObject)

- NaverStrategy에서는 한번만 호출되지만(정상 호출), serializeUser와 deserializeUser가 여러 번 호출되는 문제(비정상)
- serilalizeUser와 deserializeUser가 한 번의 클릭에 순차적으로 클릭되는 문제 발생

- deserializeUser가 여러 번 호출되는 문제 해결 방법

```jsx
app.use('/api', apiRouter);

// passport 초기화, session 연결
app.use(passport.initialize());
app.use(passport.session());
```

- passport와 관련된 코드를 serving 해주는 코드보다 뒤에 위치하도록 한다. → 그런데, 이 경우에는 deserializeUser가 호출되지 않는 문제가 발생하게 된다.

# ❓ 궁금한 점

## html에 안에 무수히 div태그가 생기는 현상

![스크린샷 2022-11-29 오후 2.48.07.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/ac5896eb-7279-41dd-9287-d5ef0168734e/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-11-29_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.48.07.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221203T081630Z&X-Amz-Expires=86400&X-Amz-Signature=8f17344bea4eab39f3d9099a012fc5adb21dcd06d55a5d90925bc3538f847ff2&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-11-29%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%25202.48.07.png%22&x-id=GetObject)

- 상세정보 모달과 로그인 모달과 같은 layer에 무수히 많은 빈 div가 들어가 있는 것을 목격
    - 처음엔 마커때문이라고 생각했지만 마커의 태그는 따로 존재하고 있었음
    - 마커 맞습니다!
- 원인과 해결방안: Marker.tsx에서 **‘return <div></div>;’** → **‘return <></>;’** 으로 바꾸면 안될까..
- → 윤우의 의견 : 컴포넌트가 아니라 메서드로 해결할 수 있지 않을까?

- API로 가져오지 않은 별도 리소스(이미지, 동영상 등)는 비동기로 처리해야 합니다. → 이 말의 의미가 뭘까

```
interface ModalFilterProps {
  isClickModalFilter: (update: boolean) => void;
  // isClickModalFilter: (update: SetStateAction<boolean>) => void; -> 그럼에도 에러 안남!
}

const ModalFilter: React.FC<ModalFilterProps> = ({ isClickModalFilter }) => {
  return <Filter onClick={() => isClickModalFilter(false)}></Filter>;
};
```

- SetStateAction이란 정확하게 무엇인가?
- [참고 자료](https://velog.io/@scy0334/201103React-Hooks-%EC%A0%95%EB%A6%AC)

- 어떻게 하면 네이버 로그인 API를 이용해서 세션을 이용한 로그인을 구현할 수 있을까? → [참고 자료](https://velog.io/@parkoon/Passport.js-%EB%A1%9C-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84%ED%95%98%EC%9D%B4)

# 🎸 기타

- 아이콘 관련 이슈로 인해 client에 yarn을 이용해서 react-icons를 설치하였습니다.

```
// 네이버 로그인 API
// CLIENT_ID=_U1exohhZA7WrCbYqOU7
// CLIENT_SECRET=R0wNo2MaR6
```

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/81beb7fd-23cd-4b31-966d-a928229f1640/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221203T081615Z&X-Amz-Expires=86400&X-Amz-Signature=33aed8ec2f2bbd4aa80bb88b7acb55bb3e1ba860f8c4b90d15b0b64ca86f787c&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22Untitled.png%22&x-id=GetObject)
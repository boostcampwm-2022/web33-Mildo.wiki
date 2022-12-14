# Mildo의 초기 성능(배포 환경)

- chrome 개발자 도구의 lighthouse를 활용하여 Mildo의 성능을 측정한 결과 `테스크톱 환경에서는 88점`, `모바일 환경에서는 58점`인 것으로 나타났다.
    - lighthouse 성능 점수가 실제 성능을 보장한다고 볼 수는 없으나, 일부 팀원이 실제로 모바일 환경에서 성능 저하를 경험했다.
- 그래서 **모바일 환경 기준** `15.4초`로 가장 성능이 가장 낮은 `Largest Contentful Paint` 항목을 집중적으로 개선하기로 하였다.

![데스크톱 환경](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/50471a95-f037-4c6a-8eda-af51f0973daf/%ED%95%9C%EB%B9%88_%EC%84%B1%EB%8A%A5.PNG.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063322Z&X-Amz-Expires=86400&X-Amz-Signature=464feb92f856e1c1056ddf32173fe414dc0004e371648794a319c694b83f9a4c&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25ED%2595%259C%25EB%25B9%2588%2520%25EC%2584%25B1%25EB%258A%25A5.PNG.png%22&x-id=GetObject)

데스크톱 환경

![모바일 환경](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/bd1ebaf4-9e9c-4dbd-959b-b04ac8eef66e/%EB%9D%BC%EC%9D%B4%ED%8A%B8%ED%95%98%EC%9A%B0%EC%8A%A41.PNG.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063332Z&X-Amz-Expires=86400&X-Amz-Signature=262f3ea50c095d67a24a2ac6b26297ab0ac56a84c2059473a4f18bcfc12bdefd&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EB%259D%25BC%25EC%259D%25B4%25ED%258A%25B8%25ED%2595%2598%25EC%259A%25B0%25EC%258A%25A41.PNG.png%22&x-id=GetObject)

모바일 환경

# 코드 스플리팅으로 bundle.js 사이즈 개선(개발 환경)

- 우선 LCP의 세부 내역을 확인한 결과 `Reduce unused JavaScript`의 시간이 5.85초로 매우 오래 걸렸는데, 가장 큰 요인은 cra로 build한 `bundle.js` 의 크기가 무려 `835.1KiB`였다.

![사용하지 않는 자바스크립트 줄이기.PNG.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a9a6bf83-1a45-4c8d-86a4-d667b22d0131/%EC%82%AC%EC%9A%A9%ED%95%98%EC%A7%80_%EC%95%8A%EB%8A%94_%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8_%EC%A4%84%EC%9D%B4%EA%B8%B0.PNG.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063351Z&X-Amz-Expires=86400&X-Amz-Signature=30c630588e31eda1e0022eb32a109bb7cbe18045f7cee9136b61bd0d303e00f0&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%2582%25AC%25EC%259A%25A9%25ED%2595%2598%25EC%25A7%2580%2520%25EC%2595%258A%25EB%258A%2594%2520%25EC%259E%2590%25EB%25B0%2594%25EC%258A%25A4%25ED%2581%25AC%25EB%25A6%25BD%25ED%258A%25B8%2520%25EC%25A4%2584%25EC%259D%25B4%25EA%25B8%25B0.PNG.png%22&x-id=GetObject)

- 이렇게 `bundle.js`가 비정상적으로 큰 이유 중 하나가 **외부 라이브러리**이다. 우리는 `로그인 모달`과 `24시간 인구 그래프`를 구현하며 각각 react-icons와 apexCharts를 사용했는데, 이것의 용량이 매우 컸던 것이다.

![사용하지 않는 자바스크립트 줄이기.PNG.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/cb97e28d-f491-46d7-bad6-60fb143f35c4/%EC%82%AC%EC%9A%A9%ED%95%98%EC%A7%80_%EC%95%8A%EB%8A%94_%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8_%EC%A4%84%EC%9D%B4%EA%B8%B0.PNG.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063401Z&X-Amz-Expires=86400&X-Amz-Signature=05a73a952c56c22919b715b13b89ca046dabed57a578afbdb4e327e368bdabe0&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%2582%25AC%25EC%259A%25A9%25ED%2595%2598%25EC%25A7%2580%2520%25EC%2595%258A%25EB%258A%2594%2520%25EC%259E%2590%25EB%25B0%2594%25EC%258A%25A4%25ED%2581%25AC%25EB%25A6%25BD%25ED%258A%25B8%2520%25EC%25A4%2584%25EC%259D%25B4%25EA%25B8%25B0.PNG.png%22&x-id=GetObject)

- 그래서 React에서 제공하는 `lazy`를 활용하여, 크기가 큰 `로그인 모달`과 `24시간 인구 그래프`를 스플리팅하였다.
    - `loadable` 등 코드 스플리팅 외부 라이브러리를 사용하지 않고 `React lazy`를 활용한 이유는
        1. 컴포넌트를 쉽게 `동적 import` 할 수 있으며,
        2. 이미 외부 라이브러리로 `bundle.js` 크기가 매우 크기 때문이다.
    
    ```jsx
    // client/src/components/infoDetailModal/infoDetailModal.tsx
    ...
    const SecondLevelComponent = lazy(
      () => import('../SecondLevelComponent/SecondLevelComponent')
    );
    ...
    return (
    ...
    {isSecondLevel && (<SecondLevelComponent ... />)}
    ...
    );
    ```
    
- `SecondLevelComponent` 가 렌더될 때 네트워크 탭에서 별도의 build 파일을 받아오는 것을 확인할 수 있다.

![캡처.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6bf74450-7685-48bf-b1b6-b3956b3188ad/%EC%BA%A1%EC%B2%98.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063415Z&X-Amz-Expires=86400&X-Amz-Signature=6286e8f17012ae7e91637534fd083659d575f8013020988432b884f9e72e2f6c&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%25BA%25A1%25EC%25B2%2598.PNG.png%22&x-id=GetObject)

- 또한, `lazy`로 코드 스플리팅을 진행한 결과 `Reduce unused JavaScript`의 시간이 5.85초에서 `4.11초`로 **1.74초 감소**하였고, `bundle.js`의 용량이 835.1KiB에서 `465.9KiB`로 **369.2KiB 감소**하였다.

![최종.PNG.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c77f5ac4-e169-455d-931d-5c652717ebda/%EC%B5%9C%EC%A2%85.PNG.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063423Z&X-Amz-Expires=86400&X-Amz-Signature=22d61194fd51d4b40b5837092bcd36803b7a270ec23f540225fbb8e1036ea5ff&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%25B5%259C%25EC%25A2%2585.PNG.png%22&x-id=GetObject)

- *~~하지만 처음엔 더 오래 걸렸다.~~*
    - 코드 스플리팅 작업 직후에 스플리팅된 파일을 바로 받아와 오히려 `Reduce unused JavaScript`의 시간이 훨씬 더 오래 걸렸다.
    
    ![캡처.PNG.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b2b4d783-637c-4cce-97a9-052f40873d1d/%EC%BA%A1%EC%B2%98.PNG.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063933Z&X-Amz-Expires=86400&X-Amz-Signature=409340013ec74c9a291d68dc90c936c4a513f3b5ea5e8f5e6c4e54c03273afca&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%25BA%25A1%25EC%25B2%2598.PNG.png%22&x-id=GetObject)
    
    - 이는 우리가 최초 코드에서 `로그인 모달`을 제한 조건 없이 바로 가져왔기 때문이다. 아래와 같이 제한 조건을 설정한 후 성능이 바로 개선되었다.
        
        ```jsx
        
        ...
        const LoginModal = lazy(() => import('../../components/LoginModal/LoginModal'));
        ...
        const SecondLevelComponent = lazy(
          () => import('../SecondLevelComponent/SecondLevelComponent')
        );
        return (
            <StyledMainPage>
              <Map
                latitude={coordinates!.latitude}
                longitude={coordinates!.longitude}
              />
              <SearchBarAndMyBtn />
              <DensityFilterList />
              <InfoDetailModal />
              {isLoginModalOpen && <LoginModal />}
              <MyInfoSideBar />
            </StyledMainPage>
          );
        ...
        ```
        
- ~~*코드 스플리팅이 무조건 시간을 줄여주는 것은 아니다.*~~
    - 혹시 몰라 크기가 작은 모달들도 `동적 import`를 해봤는데, 오히려 `bundle.js`의 크기와 `Reduce unused JavaScript`의 시간만 살짝 늘어났다. 오히려 작은 것들은 하나의 파일로 받아오는 것이 훨씬 효율적이라는 것을 알 수 있었다.
- 그러나 여전히 `bundle.js`의 크기가 너무 컸다. 가장 많은 용량을 차지하는 모듈은 apexCharts였다.

![cra-bundle-analyzer로 분석한 bundle.js의 크기 구성](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b95c7d3e-b622-4966-b76a-3fb40f852463/apexchart_%EC%A7%B1_%ED%81%BC.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063437Z&X-Amz-Expires=86400&X-Amz-Signature=426a1a079fcfd7a8adeabb33b20dae67c9773f6e22056266d78a3e645722c7dd&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22apexchart%2520%25EC%25A7%25B1%2520%25ED%2581%25BC.PNG.png%22&x-id=GetObject)

cra-bundle-analyzer로 분석한 bundle.js의 크기 구성

- 이를 위한 해결 방법으로는 apexCharts 라이브러리를 사용하지 않거나, 다른 build 방법을 모색하는 것이 있다.

# CRA에서 vite로 번들러 마이그레이션(개발 환경)

- `24시간 인구 그래프`가 apexCharts를 매우 의존하고 있어 대체하기가 어려웠다.
- 그래서 build 도구를 `vite`로 변경하기로 결정하였다. 이유는 cra보다 `bundle.js` 파일의 크기를 크게 줄여줄 것이라고 기대했고, cra로 생성한 프로젝트도 `vite`로 쉽게 migration 할 수 있을 것으로 판단했기 때문이다.
- `vite.config.js` 파일 생성을 위해 기본 라이브러리들을 설치하였고, 기본 환경을 세팅하였다.
    
    ```jsx
    // client/vite.config.ts
    import { defineConfig } from 'vite';
    import react from '@vitejs/plugin-react';
    import viteCompression from 'vite-plugin-compression';
    
    export default defineConfig({
      plugins: [react(), viteCompression()],
      server: {
        open: true,
        port: 3000
      }
    });
    ```
    
- vite 적용 후 cra 대비 `Reduce unused JavaScript`의 시간이 4.11초에서 `3.6초`로 **0.51초 감소**하였고, 빌드된 `번들 파일`의 크기는 465.9KiB에서 `104.2KiB`로 **361.7KiB 감소**하였다.

![바이트 배포.PNG.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/086b2172-dec7-4d1e-b17f-c79171b14706/%EB%B0%94%EC%9D%B4%ED%8A%B8_%EB%B0%B0%ED%8F%AC.PNG.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063456Z&X-Amz-Expires=86400&X-Amz-Signature=21d872b7a644994b0987906b48dd24eabc42048402a4f510d1fcb3f8faba71af&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EB%25B0%2594%25EC%259D%25B4%25ED%258A%25B8%2520%25EB%25B0%25B0%25ED%258F%25AC.PNG.png%22&x-id=GetObject)

- 최종적으로 MainPage도 스플리팅을 진행하였고, 개발에 사용되는 chrome의 확장 프로그램을 중지 시켜 `Reduce unused JavaScript`는 `0.3초`로, `번들 파일`은 `65.6KiB`로 감소하였다.

![진짜 최종.PNG.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e5c05c86-2786-4be3-af48-0c5ea269d4ff/%EC%A7%84%EC%A7%9C_%EC%B5%9C%EC%A2%85.PNG.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063505Z&X-Amz-Expires=86400&X-Amz-Signature=72ada570a021503c0430e6d477ac43dc6f7d62c3a7e979ca7f0046f03489feb3&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%25A7%2584%25EC%25A7%259C%2520%25EC%25B5%259C%25EC%25A2%2585.PNG.png%22&x-id=GetObject)

- 그러나 여전히 LCP의 다른 부분에서 시간 지연이 발생하는 것으로 나타난다.
    
    ![진짜 최종2.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/9200926a-cdd5-46e3-949d-0d1b5b32a4a4/%EC%A7%84%EC%A7%9C_%EC%B5%9C%EC%A2%852.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063513Z&X-Amz-Expires=86400&X-Amz-Signature=9c59ae6f1508525872c10729eae3b08587608a92fde6b4ee46fd73ca2fa45a80&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%25A7%2584%25EC%25A7%259C%2520%25EC%25B5%259C%25EC%25A2%25852.PNG.png%22&x-id=GetObject)
    
- *~~사실 몇 가지 어려움이 있었다~~*
    - `vite` 적용 후  vscode가 네이버 maps api에서 제공하는 namespace `naver`를 인식하지 못했는데, `vite` 설정 과정에서 `tsconfing`의 `types 옵션`을 함부로 변경해서 그런 것이었다.
        
        → `tsconfig` 옵션을 다시 되돌려 해결했다.
        
    - `vite` 적용 직후에는 **LCP 시간이 비정상적으로 증가**하였다. 알고 보니 `vite`의 개발 환경과 배포 환경의 차이었고, build 후 실행하여 배포 환경과 유사하게 조성하니 정상적으로 시간이 감소하였다.
        
        ![바이트 처음.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/20a1496e-4e54-468d-b810-e7b0f7f61570/%EB%B0%94%EC%9D%B4%ED%8A%B8_%EC%B2%98%EC%9D%8C.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063524Z&X-Amz-Expires=86400&X-Amz-Signature=27012b42dffdade1f3b4270158fd1a6cc9718d2ae2199454683b5684b419ad62&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EB%25B0%2594%25EC%259D%25B4%25ED%258A%25B8%2520%25EC%25B2%2598%25EC%259D%258C.PNG.png%22&x-id=GetObject)
        

# 기타 개선 사항(개발 환경)

- Preload Largest Contentful Paint Image와 Eliminate render-blocking resources, Enable text compression을 중점적으로 개선하고자 했다.

## Preload Largest Contentful Paint Image

- Mildo에서 `Preload Largest Contentful Paint Image`가 오래 걸리는 핵심적인 이유는 네이버 maps api를 통해 지도 이미지를 매우 많이 불러오기 때문이다.
    
    ![가장 큰 문제는 네이버 지도.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c93b09f5-9c44-49ce-8671-af897b7c904c/%EA%B0%80%EC%9E%A5_%ED%81%B0_%EB%AC%B8%EC%A0%9C%EB%8A%94_%EB%84%A4%EC%9D%B4%EB%B2%84_%EC%A7%80%EB%8F%84.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063624Z&X-Amz-Expires=86400&X-Amz-Signature=283c33a315443e8e501ca922310cfecaefd07fcb18be831f741ede520e501927&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EA%25B0%2580%25EC%259E%25A5%2520%25ED%2581%25B0%2520%25EB%25AC%25B8%25EC%25A0%259C%25EB%258A%2594%2520%25EB%2584%25A4%25EC%259D%25B4%25EB%25B2%2584%2520%25EC%25A7%2580%25EB%258F%2584.PNG.png%22&x-id=GetObject)
    
- 모바일 환경에서도 10장이 넘는 사진을 한 번에 받아온다.
    
    ![이미지.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3a4f7cee-e0f2-4087-92a1-e43989464e67/%EC%9D%B4%EB%AF%B8%EC%A7%80.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063634Z&X-Amz-Expires=86400&X-Amz-Signature=82d19730c145b4d11074d42ea8a67f9addc6ae921444f0effde8daf8f2036eda&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%259D%25B4%25EB%25AF%25B8%25EC%25A7%2580.PNG.png%22&x-id=GetObject)
    
- `Preload Largest Contentful Paint Image`의 시간을 줄이는 방법 중 Mildo의 상황에 가장 적합한 것은 브라우저가 이미지의 크기를 미리 정할 수 있게 각 이미지 태그에 preload 설정을 걸어주는 것이다.
- 그러나 네이버 maps api의 지도 이미지를 직접 컨트롤할 방법이 없어 **근본적인 문제해결이 불가능했다.**
- 그래서 최대한 지도 이미지를 적게 불러오고자 네이버 지도의 기본 줌을 14에서 16으로 축소하였고, `Preload Largest Contentful Paint Image` 시간이 3.13초에서 `2.17초`로 **0.96초 감소**하였다.

![기본 줌 줄임.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e56582c7-d474-42d6-ad81-a6aa4254c18c/%EA%B8%B0%EB%B3%B8_%EC%A4%8C_%EC%A4%84%EC%9E%84.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063644Z&X-Amz-Expires=86400&X-Amz-Signature=aec89b3185c787f77072f084cbde5f003a811855323122e5199e29cf17507001&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EA%25B8%25B0%25EB%25B3%25B8%2520%25EC%25A4%258C%2520%25EC%25A4%2584%25EC%259E%2584.PNG.png%22&x-id=GetObject)

## Eliminate render-blocking resources

- index.html에서 네이버 maps api `script 태그`가 다른 DOM의 렌더링을 차단하여 시간이 지연되어 발생하는 시간이다.
- 이에 해당 `script 태그`에 `defer` 속성을 추가하였고, 이 `script 태그`와 상관없이 페이지 내 다른 DOM이 생성되게 만들어 `Eliminate render-blocing resources` 문제를 완전히 해결하였다.
    
    ![async 더한 이후.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/914287e2-9b89-41cd-aa2e-22c235dafb0d/async_%EB%8D%94%ED%95%9C_%EC%9D%B4%ED%9B%84.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063653Z&X-Amz-Expires=86400&X-Amz-Signature=48c5c758a5a2fc7d78127a33c4a867f0895e4f28fbb186e1a3f33de730a495cb&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22async%2520%25EB%258D%2594%25ED%2595%259C%2520%25EC%259D%25B4%25ED%259B%2584.PNG.png%22&x-id=GetObject)
    

## Enable text compression(배포 환경)

- 실제 배포 환경에서 lighthouse 성능을 다시 측정하였는데, `Enable text compression`라는 새로운 문제와 함께 번들 파일의 크기가 `307.1KiB`로 커진 문제가 발생하였다.
    
    ![1.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8b9bd9ff-19ed-4793-a23c-0cc882c71e39/1.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063703Z&X-Amz-Expires=86400&X-Amz-Signature=9e669e8aa6e1e1e7f26fd26b64227a17e517096b4868e065951ead31ce7a8720&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%221.PNG.png%22&x-id=GetObject)
    
- 이에 번들 파일의 `Response Headers`를 확인하니 `Content-Encoding` 헤더가 비어있었고, 번들 파일이 제대로 압축되지 않았다는 것을 알 수 있었다.
    
    ![2.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2816f6b4-285f-4572-8d4e-fea0bd503bb6/2.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063709Z&X-Amz-Expires=86400&X-Amz-Signature=19ad068044bbda8241074eee40a08295c38e302a7af00f99723d68444ab15d0d&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%222.PNG.png%22&x-id=GetObject)
    
- 그래서 번들 파일을 제공하는 `nginx` 서버에서 압축을 위해 `gzip` 설정을 사용하였다.
    - /etc/nginx/nginx.config
    
    ![캡처.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e580d6b8-54dd-443d-86ae-7f56d9372bb3/%EC%BA%A1%EC%B2%98.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063717Z&X-Amz-Expires=86400&X-Amz-Signature=125dd2449b41fc47e312e6da4b9d8e8e1ffdf670312b77558bc8d1217d053c98&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%25BA%25A1%25EC%25B2%2598.PNG.png%22&x-id=GetObject)
    
- 번들 파일의 `Response Headers`에서 `Content-Encoding` 헤더의 `gzip`이 제대로 설정된 것을 확인할 수 있다.
    
    ![해결2.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/9c545540-f898-46a6-add0-d222228950f3/%ED%95%B4%EA%B2%B02.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063724Z&X-Amz-Expires=86400&X-Amz-Signature=8f3b53d80dd8f927cfb787ef1a4556a58ce8a95ca2499e1ee5074874b5a97883&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25ED%2595%25B4%25EA%25B2%25B02.PNG.png%22&x-id=GetObject)
    
- 결과적으로 압축을 통해 `Enable text compression` 문제를 해결하였고, 번들 파일의 크기가 정상적으로 돌아왔다.
    - ~~*이 과정에서 MainPage를 다시 번들 파일로 합쳐 용량이 살짝 증가했다.*~~
    
    ![해결1.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d0bb86dc-1d9c-4f83-9cfb-4b01fda29873/%ED%95%B4%EA%B2%B01.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063731Z&X-Amz-Expires=86400&X-Amz-Signature=7b704372f3dd79d6d4c324a2a28a2a9b948242890b0273ae7dc965f47cc2d252&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25ED%2595%25B4%25EA%25B2%25B01.PNG.png%22&x-id=GetObject)
    

# 결과(배포 환경)

- 최종적으로 배포 환경에서 데스크톱 환경의 점수는 `98점`으로 **10점 증가**했고, 모바일 환경의 점수는 `76점`으로 **18점 증가**했다.
- 특히, 모바일 환경에서 `Largest Contentful Paint` 시간이 `6.6초`로 이전 대비 **8.8초나 감소**하였고, 다른 세부 항목들도 함께 개선된 것을 확인할 수 있었다.

![데스크톱 환경.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8a097744-4071-4d89-b82d-ffb02ef74ae7/%EB%8D%B0%EC%8A%A4%ED%81%AC%ED%86%B1_%ED%99%98%EA%B2%BD.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063741Z&X-Amz-Expires=86400&X-Amz-Signature=5b87c3ef3901cc643fe839867192d461fee136f1e7325a8be1b6e2d7c899ac9a&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EB%258D%25B0%25EC%258A%25A4%25ED%2581%25AC%25ED%2586%25B1%2520%25ED%2599%2598%25EA%25B2%25BD.PNG.png%22&x-id=GetObject)

![모바일 환경1.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/075cbc5a-1061-41a4-b812-c2e37509561e/%EB%AA%A8%EB%B0%94%EC%9D%BC_%ED%99%98%EA%B2%BD1.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063751Z&X-Amz-Expires=86400&X-Amz-Signature=e68f63ae77a0a19177fe9db7490393bb77009bede08880a7c791257805045a69&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EB%25AA%25A8%25EB%25B0%2594%25EC%259D%25BC%2520%25ED%2599%2598%25EA%25B2%25BD1.PNG.png%22&x-id=GetObject)

- 다만, 여전히 `Preload Largest Contentful Paint Image`로 인한 지연이 발생하고 있어 추후에 개선이 필요해 보인다.
- 그래도 코드 스플리팅과 `vite`를 통해 처음에 의도했던 바와 같이 `Reduce unused JavaScript`의 시간을 매우 크게 줄였고, 성능 개선에도 유의미한 성과가 있었다.
    
    ![모바일 환경2.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e3bd37ca-6825-40b8-9b98-a2fc5fea399f/%EB%AA%A8%EB%B0%94%EC%9D%BC_%ED%99%98%EA%B2%BD2.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221214T063800Z&X-Amz-Expires=86400&X-Amz-Signature=36f51199433ec34079e155895ddf40330b0050616a5e347f29e5662304ca9f2d&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EB%25AA%25A8%25EB%25B0%2594%25EC%259D%25BC%2520%25ED%2599%2598%25EA%25B2%25BD2.PNG.png%22&x-id=GetObject)
    

# 팀원들한테 설명해줘야는거

- 코드 스플리팅한 부분, 안한 부분은 왜 안했는지
- vite 적용 과정, vite.config.ts, package.json 바꾼거, 추가적으로 설치한 라이브러리, 환경변수 바꾼이유
    
    [https://cathalmacdonnacha.com/migrating-from-create-react-app-cra-to-vite](https://cathalmacdonnacha.com/migrating-from-create-react-app-cra-to-vite)
    
- Preload Largest Contentful Paint Image 개선 못한 이유
- defer 대신 async 사용한 이유
- github actions 손댄거
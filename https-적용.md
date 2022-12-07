# ✂️ 분배된 이슈

- https 적용(#32)

# 🚩 구현 목표

- Mildo에 https 적용하여 사용자 위치 추적 기능 구현

# 🍀 세부 목표

- domain 구매
- ssl 인증서 구매
- nginx에 https 적용
- 네이버 지도 api, 네이버 Oauth 주소 변경
- 서버 요청을 proxy 설정

# 🖥️ 구현 내용

## 도메인 적용하기

- godaddy에서 [[mildo.live](http://mildo.live/)](http://mildo.live) 도메인 구매 완료
- godaday에서 [[mildo.live](http://mildo.live/)](http://mildo.live) 도메인 dns 연결을 우리 ip 118.67.143.49로 설정
    - 내 제품 - dns 레코드
    
    ![다운로드.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/110093ec-9d03-48dc-ab4a-541750336c1d/%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221207T130247Z&X-Amz-Expires=86400&X-Amz-Signature=8861331c095c0c749e73f5cde0d22dc129b77cf809db0ff4937a30c1d06fdf6a&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EB%258B%25A4%25EC%259A%25B4%25EB%25A1%259C%25EB%2593%259C.png%22&x-id=GetObject)
    
- 배포 서버의 nginx에서 도메인 적용
    - /etc/nginx/sites-enabled/default.conf에서 server name을 아래와 같이 적용
        
        ![nginx.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8d439efc-c648-48fe-9c06-0abb7b0dd8a8/nginx.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221207T130303Z&X-Amz-Expires=86400&X-Amz-Signature=be9bf9d0b7f51550edde7cf86b26e761437a8811f2748648e05f0dcd5aae47df&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22nginx.PNG.png%22&x-id=GetObject)
        
    - 네이버 지도 api에서 도메인을 허용 후 nginx 재시작하면 도메인 적용
        
        ![캡처.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d2b79d79-3ef3-45b4-be13-9bd026ef0240/%EC%BA%A1%EC%B2%98.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221207T130312Z&X-Amz-Expires=86400&X-Amz-Signature=75441f26460c1573c7d0567c40fb05890985ee924685fe4d9533afa5ec5e9dc1&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%25BA%25A1%25EC%25B2%2598.PNG.png%22&x-id=GetObject)
        
- 어김없이 cors에러 발생
    - 백엔드의 .env의 client url을 도메인으로 변경하여 해결
    - https 적용 후 다시 변경해야해서 github actions secret을 일단 냅둠
    
    ![cors 에러.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c6ffa2fc-f42b-486e-934b-255ac4c18e38/cors_%EC%97%90%EB%9F%AC.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221207T130322Z&X-Amz-Expires=86400&X-Amz-Signature=499700547b82cee3bc88449b077d773652988bfe8633a8db7d4dbf524f3a2705&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22cors%2520%25EC%2597%2590%25EB%259F%25AC.PNG.png%22&x-id=GetObject)
    
- ip 주소에서 도메인으로 리다이렉트 시키지 않으면 ip 주소로도 접속이 되고 ip 주소에서는 cors에러가 계속 발생하므로 리다이렉트 시켜줘야함
    - /etc/nginx/sites-enabled/default.conf에서 server{} 를 새로 하나 아래와 같이 만든다
        
        ![리다이렉트.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/de8a1cc9-5394-400f-b615-ef0930646d7e/%EB%A6%AC%EB%8B%A4%EC%9D%B4%EB%A0%89%ED%8A%B8.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221207T130338Z&X-Amz-Expires=86400&X-Amz-Signature=4adfe1fa6665521461f8b57c6ec54d00295757dd80a684801fe6350af40f70b8&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EB%25A6%25AC%25EB%258B%25A4%25EC%259D%25B4%25EB%25A0%2589%25ED%258A%25B8.PNG.png%22&x-id=GetObject)
        

## https 적용하기

- letsencrypt ssl 인증서를 받기 위한 certbot 설치
    - 우분투에 인증서를 받기 위한 certbot은 여러 개가 있는데 그냥 아래거 사용함

```jsx
$ sudo add-apt-repository ppa:certbot/certbot
$ sudo apt-get install python-certbot-nginx
```

- sudo certbot --nginx -d `자신의도메인` 입력하면 뭐 또 입력하라고 나오는데 대충 동의하고 인증서 설치
    - 설치 경로는 /etc/letsencrypt/live/www.mildo.live/ 인증서 pem과 key pem 다 들어 있음
- /etc/nginx/sites-enabled/default.conf에서 기존 http 연결을 아래와 같이 설정하여 https 연결로 바꾸기
- 프로토콜이 달라 Mixed Content 에러 발생
    - https에서 http로 요청하면 에러가 발생하니 proxy 설정을 해줘야함
    
    ![cors2.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c1836b35-904a-4697-8aad-1dba74e2d1c5/cors2.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221207T130350Z&X-Amz-Expires=86400&X-Amz-Signature=2e67dec2d9ca476e3f158e9a97ecf00d58957c96df7fd3d382b4d371d33e67c0&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22cors2.PNG.png%22&x-id=GetObject)
    
    - 아래와 같이 443 포트에서 /api로 접속을 하면 백엔드 서버로 보내주면 됨
        - client에서 사용하는 환경변수는 [https://www.mildo.live/api](https://www.mildo.live/api)로 바꿔주면 되는데 그럼 알아서 [[http://www.mildo.live:3001/api로](http://www.mildo.live:3001/api%EB%A1%9C)](http://www.mildo.live:3001/api로) 대리 전달함
        - 여기서 몇시간 걸렸는데 알고 보니 location /api 부분에 try_files가 있으면 안됐음
            - 자꾸 404 에러가 났었는데 정확한 이유는 여기 보기 [https://slog97.tistory.com/40](https://slog97.tistory.com/40)
        
        ![캡처.PNG](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/84f44e16-98c5-462f-af80-d275653948ad/%EC%BA%A1%EC%B2%98.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221207T130404Z&X-Amz-Expires=86400&X-Amz-Signature=f8f9f51a1b18cd87e43e6558c057862e668e8ca2808e909c82bd023c0b0f5abe&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25EC%25BA%25A1%25EC%25B2%2598.PNG.png%22&x-id=GetObject)
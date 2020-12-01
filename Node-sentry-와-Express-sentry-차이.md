결론 : express 에서 

1. runtime
2. runtime_name
3. server_name
4. transaction ( API )
5. url
6. user ip 
7. browser 

추가 될것입니다. 

좌 : express sentry, 우 node sentry 

(1)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bb62c201-9cbd-4fde-b8ba-143589431632/_2020-12-01__1.06.16.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/bb62c201-9cbd-4fde-b8ba-143589431632/_2020-12-01__1.06.16.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20201201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20201201T135031Z&X-Amz-Expires=86400&X-Amz-Signature=55aa3565f812ce57636267a3cd4fd4411687a9cf101d17552feee050ac4efbcf&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22_2020-12-01__1.06.16.png%22)

→ express sentry 에서만 

1. userIP
2. browser
3. runtime 

정보를 맨 처음에 크게 띄워줌  

(2)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f9f3fb3f-50ff-4ba4-809d-cb7b9e12aab5/_2020-12-01__1.07.34.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f9f3fb3f-50ff-4ba4-809d-cb7b9e12aab5/_2020-12-01__1.07.34.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20201201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20201201T135053Z&X-Amz-Expires=86400&X-Amz-Signature=45ce4f4a766677e21bec092a4b3892d5da38515a25efa191b08c4c08cf2b2520&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22_2020-12-01__1.07.34.png%22)

→ express sentry 에서

1. runtime
2. runtime_name
3. server_name
4. transaction ( API )
5. url
6. user ip 

정보 추가 

(3)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/08aa2bf5-22e3-4e6d-abf0-f4064222629e/_2020-12-01__1.10.58.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/08aa2bf5-22e3-4e6d-abf0-f4064222629e/_2020-12-01__1.10.58.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20201201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20201201T135119Z&X-Amz-Expires=86400&X-Amz-Signature=341cbac8c287cb081dd43fc52abb43ea135e94cf0524bffbe9b8b51ff96ddc8d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22_2020-12-01__1.10.58.png%22)

→ express sentry 에서

1. transaction 정보 , url
2. Header 정보
3. User 정보
4. Runtime  정보 추가 

SDK 는 동일 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f3434c96-238d-4167-ab4d-40078b9b7b85/_2020-12-01__1.13.18.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f3434c96-238d-4167-ab4d-40078b9b7b85/_2020-12-01__1.13.18.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20201201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20201201T135129Z&X-Amz-Expires=86400&X-Amz-Signature=75da70b67a412ff26e0d16a1828ccf3833c0c2d1c8376fdf558c3332839c1d42&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22_2020-12-01__1.13.18.png%22)

→ express sentry 에서 

1. runtime
2. runtime.name
3. server_name
4. transaction
5. url
6. user 

추가
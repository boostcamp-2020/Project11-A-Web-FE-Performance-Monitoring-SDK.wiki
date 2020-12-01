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

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bb62c201-9cbd-4fde-b8ba-143589431632/_2020-12-01__1.06.16.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bb62c201-9cbd-4fde-b8ba-143589431632/_2020-12-01__1.06.16.png)

→ express sentry 에서만 

1. userIP
2. browser
3. runtime 

정보를 맨 처음에 크게 띄워줌  

(2)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f9f3fb3f-50ff-4ba4-809d-cb7b9e12aab5/_2020-12-01__1.07.34.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f9f3fb3f-50ff-4ba4-809d-cb7b9e12aab5/_2020-12-01__1.07.34.png)

→ express sentry 에서

1. runtime
2. runtime_name
3. server_name
4. transaction ( API )
5. url
6. user ip 

정보 추가 

(3)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/08aa2bf5-22e3-4e6d-abf0-f4064222629e/_2020-12-01__1.10.58.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/08aa2bf5-22e3-4e6d-abf0-f4064222629e/_2020-12-01__1.10.58.png)

→ express sentry 에서

1. transaction 정보 , url
2. Header 정보
3. User 정보
4. Runtime  정보 추가 

SDK 는 동일 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f3434c96-238d-4167-ab4d-40078b9b7b85/_2020-12-01__1.13.18.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f3434c96-238d-4167-ab4d-40078b9b7b85/_2020-12-01__1.13.18.png)

→ express sentry 에서 

1. runtime
2. runtime.name
3. server_name
4. transaction
5. url
6. user 

추가
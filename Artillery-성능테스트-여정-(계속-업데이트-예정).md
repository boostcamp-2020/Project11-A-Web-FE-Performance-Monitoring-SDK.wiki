드디어 로그인을, 회원가입을 구현했다. 구현 기념으로 우리 API 의 성능을 테스트해보고 싶었다. 

Artillery 설치 → 설정을 거쳐 드디어 테스트! 

### 11/25 (첫날)

1. 60초 동안 1초마다 100개의 요청이 오도록 설정 

```json
"target": "http://localhost:3000",
        "phases": [
            {"duration": 60, "arrivalRate": 100}
 ],
```

 

2. req 의 이메일, 패스워드 값을 설정해주고 로그인 api를 테스트했다. 

```json
"scenarios": [
        {
            "name": "User Login",
            "flow": [
                {"post":
                    {
                        "url":"/api/auth/login",
                        "json": {"email":"asdfsg@naver.com","pwd":"asksA1@aa!"}
                    }
                }
            ]
        }
    ]
```

3. 결과는..? 

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e0a37460-a55e-4166-97c7-f6734c1a709e/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20201124%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20201124T190650Z&X-Amz-Expires=86400&X-Amz-Signature=25f705feca767358defabb4a2473380ea02e24f319b3c33559dbd9449fcedb69&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)


총 6000개 요청 중에서 544개만 성공했다.

그리고 최소로 걸린 시간은 0.9초 , 최대로 걸린 시간은 119초로 응답을 받는데 평균 114초의 시간이 걸린것이다. 

처음 성능테스트를 해보지만 일단 안좋은 결과인건 분명해보인다. 

앞으로 이 결과를 어떻게 개선할 수 있을까???!

coming soon.. 


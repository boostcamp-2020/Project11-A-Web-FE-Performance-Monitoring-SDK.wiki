### Token 저장: Local storage vs Cookie 

- 결론 안났다. 수요일에 다시 결론 내기로 ! 
> login에 따른 token 어디에 저장할 것인가
> 
#### Local Storage
- 장점
    - 쿠키에 비해 많은 정보를 저장할 수 있음 (쿠키에 4KB, localStorage 는 MB 단위)
    - 쿠키와 달리 필요할 때만 Request를 담아 보낼 수 있다.
- 단점
    - 보안성이 취약하며, 이를 해결하기 위해 토큰에 Origin IP정보를 담아 보내지만 구현이 복잡하다.
        - token: asdf23923j239f1j3f
            - {
                user: 1,
                ip: 111.111.111.111 // client IP // 이동중에 이사이트를 쓰면? 바뀜  
            }
            ->-> req.header.originIp === token.ip
            request.ip / token.ip 
            
            로그인할 때마다 내 기기 IP 의 토큰을 새로 준다.
            그럼 ? 내가 이동해서 IP가 바뀌면 (wifi 바뀜) request IP != token. ip
    - OAuth의 경우 토큰방식으로 구성되어 있어서, passport를 사용하지 않고 직접 구현해야 한다.
    - 이동중에 originIP가 바뀔경우 다시 로그인해야한다.
    
#### Cookie
- 장점
    - 구현이 간단하며, Passport-OAuth를 사용하기 쉽다.
- 단점
    - 원하지 않을때도 request에 쿠키정보를 계속 담아서 보낸다.
    - 저장공간이 부족하다.
    - 로그아웃 API를 따로 만들어야한다.

[로컬스토리지 취약성](https://snyk.io/blog/is-localstorage-safe-to-use/)
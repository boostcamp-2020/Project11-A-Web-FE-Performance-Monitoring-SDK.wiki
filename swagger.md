### swagger 사용법
> 주말동안 사용해본 swagger 기능에 대한 공유
 - postman 처럼 기능이 있어서 전부 테스트하면 됨! (postman 을 쓰지 않고 테스트 할 수 있음! )
 - 목록도 뜬다
 - 나누는 법을 같이 찾아보자!
 - JWT 토큰과 같이 로그인 상태를 유지할 경우를 알아보자.

### production과 development env에 따라 swagger route 구분 방법
Q. API Key -> .env 파일에 넣어두면 되지 않을까?!! 

### 0. 기존 Notion 을 이용한 API 문서화의 문제점

→ 변경을 추적하기 어렵다 

→ 변경이 생길 때마다 프론트엔드에게 새로운 파일을 전달해줘야 한다. 

→ 엑셀과 같은 문서화 도구들은 중복을 추상화하기 어렵다. 

ex) '게시글 작성' 과 '댓글 작성' API 의 response body 포맷이 동일하다고 치면, API 문서화에 특화된 도구들은 이걸 따로 분리해서 참조할 수 있게 만들어져 있다. 중복 제거는 확장성을 위해 중요한데 기존에 쓰던 엑셀이나 노션등 도구들은 중복 제거가 힘들다.

결론 : API 문서화에 특화된 도구인 **Swagger**를 사용하기로 했다. 

### 1. Swagger

→ Swagger는 OpenAPI 스펙을 맞춘 api-docs를 이용하여 html 페이지를 만들어주는 오픈소스 프레임워크

### 2. Open API

HTTP API 의 문서화 방식의 표준화 스펙 / Restful API 를 규칙에 맞게 json 과 yaml 형식을 표현 

### 3. Swagger

1. **Swagger Editor** 

→ API 생성, 편집, 검증 및 테스트용 웹 기반 편집기 

→ 아래는 공식 문서에 있는 예제이다. 여기서 테스트 하면서 만들어보자!  

[Swagger Editor](https://editor.swagger.io/)

2. **Swagger UI**

→ 시각화와 테스트를 위한 웹 기반 인터페이스 

→ 아래는 위의 예제를 시각화 시킨것이다! 

[Swagger UI](https://petstore.swagger.io/?_ga=2.14353335.1863730659.1606122727-786706581.1606122727)

### Q. swagger-jsdocs vs yaml 파일 사용?!

1. swagger-jsdocs : comment 형식으로 쉽게 API 명세를 작성하게 해준다.  (기존 방식) / 컴파일 할때마다 자동으로 번들 해준다. 

 → but 파일 하나가 길어질 수 있다.  

 2.  yaml 파일 : 폴더 하나로 정리할 수 있고, 공통으로 사용되는 코드를 나눌 수 있다.  직접 bundle 해줘야 한다. 

Q. definition 과 schema 의 차이점? 

A. definition 은 openAPI 2.0 → components/schema 로 openAPI 3.0 에서 변경되었다. 

```bash
// 우리 코드 // ~~~ 
definitions:
  User:
    properties:
      id:
        type: number
      email:
        type: string
      image:
        type: string
      displayName:
        type: string
      phoneNumber:
        type: string
        nullable: true
// 공식 문서 
schemas:
    User:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
```

Q. openAPI 버전 명시 안해줘도 되는지?

해줘야 한다. 해주지 않았을 시 2.0 으로 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5fef3e79-1820-4c36-a92b-3d88daa66014/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5fef3e79-1820-4c36-a92b-3d88daa66014/Untitled.png)

### Reference

[백엔드가 이정도는 해줘야 함 - 6. API 스펙 설계와 문서화 방식 결정 - (2)](https://velog.io/@city7310/%EB%B0%B1%EC%97%94%EB%93%9C%EA%B0%80-%EC%9D%B4%EC%A0%95%EB%8F%84%EB%8A%94-%ED%95%B4%EC%A4%98%EC%95%BC-%ED%95%A8-6.-API-%EC%8A%A4%ED%8E%99-%EC%84%A4%EA%B3%84%EC%99%80-%EB%AC%B8%EC%84%9C%ED%99%94-%EB%B0%A9%EC%8B%9D-%EA%B2%B0%EC%A0%95-2)

[About Swagger Specification | Documentation | Swagger](https://swagger.io/docs/specification/about/)
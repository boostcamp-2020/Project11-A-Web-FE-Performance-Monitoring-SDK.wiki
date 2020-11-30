### SDK 명령어 정리

```jsx
처음 다운 받을 때 전체 설치 
$ yarn install / 의존성 전체 설치 

$ lerna install -g / lerna 전역으로 설치 

여기까지 하면 다 설치 된 것이다. 이후부터는 아래 
---------
- 전체 패키지 빌드 
$ lerna run build

- 배포하고 싶을 때 
npm 로그인한 뒤 (npm login) -> $ lerna publish 

- 개별 패키지에 모듈 설치하고 싶을 때 
$ lerna add axios --scope=core / axios 를 core 패키지에 설치하겠다 

- 패키지 새로 만들고 싶을 때 
$ lerna create [PACKAGE_NAME]

name: @santry/~ 
- package.json 
"main": "dist/index",
"types": "dist/index",
"files": [
    "dist"
 ],

"scripts":{
"build": "tsc -p ./tsconfig.json",
}

넣어준다.
```
## Webpack Optimization 적용기
### Begin
번들링 최적화를 적용하기 위해서는 먼저 우리 프로젝트의 번들 상황을 먼저 알아보아야 한다고 생각했다.  
[Webpack-bundle-analyzer](https://www.npmjs.com/package/webpack-bundle-analyzer)를 사용하면 웹팩의 결과물을 시각화하여 볼 수 있다고하여 webpack-bundle-analyzer를 웹팩 plugin으로 적용했다.  
첫 결과는 아래와 같았다.   
<img src="https://user-images.githubusercontent.com/37240495/101628257-e221bd00-3a62-11eb-833b-320758871733.png" width=400/>

material-ui의 icon과 core를 모두 다 가져오고 있었다.   

### Tree-shaking?
프로젝트에서 사용하는 것들만 import해서 사용하기 위해 material-ui의 [When and how to use tree-shaking?](https://material-ui.com/guides/minimizing-bundle-size/#when-and-how-to-use-tree-shaking)의 글을 읽어보았다.   
tree-shaking을 지원하지 않는 번들러를 사용한 경우에 필요한 instruction이라고 적혀있었고, 현재 사용중인 4버전대의 webpack은 tree-shaking을 지원하고 있었다.
>The following instructions are only needed if you want to optimize your development startup times or if you are using an older bundler that doesn't support tree-shaking.

그렇다면 웹팩이 아닌 ts를 js로 컴파일하는 과정에서 tree-shaking을 막는 무언가가 있는 것일까??   
웹팩에서 설명하고 있는 [tree-shaking](https://webpack.js.org/guides/tree-shaking/)을 보면 ES2015 module syntax에 의존한다고 나와있다.
> It relies on the static structure of ES2015 module syntax, i.e. import and export.

현재 tsconfig에서 module code generation 옵션을 정할 수 있는 module 부분이 commonjs로 되어있었고,    
이 때문에 번들링 이전에 컴파일 하는 과정에서 import, export 를 require로 바꾸고 있었던 것이었다.    
module 옵션을 es6로 바꾸고 다시 build를 진행해보았다.   

<img src="https://user-images.githubusercontent.com/37240495/101630296-0f239f00-3a66-11eb-969b-d2830433be59.png" width=700/>

material-ui의 모든 icon 들을 가져오던 것에서 import한 모듈(컴포넌트)만을 가져오는 것으로 변경된 것을 확인할 수 있었다.

### Minify
더 압축하기 위해 필요없는 코드를 지워보자.   
불필요한 공백이나, 주석 과 같은 렌더링 과정에 필요없는 코드를 제거 할 수 있는데 이를 Minify (압축) 라고 부른다.

이를 위해 CSS 공백을 줄여주는 Optimize CSS Assets Plugin을 설치하였다.
JS의 주석을 제거해주기 위해서는 Terser Plugin으로 drop_console 옵션을 설정해주었다.

아래와 같이 License 관련 주석이 포함 되던 것에서 LICENSE.txt 파일로 따로 분리된 것으로 주석이 제거됨을 확인할 수 있었다.   
아주 작지만 전체 번들의 사이즈도 줄어들었다.

<img src="https://user-images.githubusercontent.com/37240495/101631082-23b46700-3a67-11eb-8e7e-11370ba6f2f6.png" width=500/>
<img src="https://user-images.githubusercontent.com/37240495/101631179-46468000-3a67-11eb-949b-c156540f5aab.png" width=400/>


### Code Splitting
사용자가 보는 첫 렌더링 화면에 필요 없는 코드를 분할 하여, 이후 필요할때 마다, 불러오는 방식을 사용하면 코드 더 줄일 수 있다.     
그렇다면 **어디에** 코드 분할을 도입할 수 있을까?   


React 공식 문서를 참고하면 아래와 같이 설명되어 있다.
>#### Route-based code splitting
>앱에 코드 분할을 어느 곳에 도입할지 결정하는 것은 조금 까다롭습니다. 여러분은 사용자의 경험을 헤치지 않으면서 번들을 균등하게 분배할 곳을 찾고자 합니다.     
>이를 시작하기 좋은 장소는 라우트입니다. 웹 페이지를 불러오는 시간은 페이지 전환에 어느 정도 발생하며 대부분 페이지를 한번에 렌더링하기 때문에 사용자가 페이지를 렌더링하는 동안 다른 요소와 상호작용하지 않습니다.

현재 페이지별로 Route 설정이 되어있으므로 Route 에 설정되어 있는 Component들에 대해 React.lazy 로 dynamic import 하도록 하였다.   
그 결과는 아래와 같았다.(참고: 위의 tree-shaking과 시점차이가 있어 번들 size는 차이가 있음)            
<img src="https://user-images.githubusercontent.com/37240495/101635792-c839a780-3a6d-11eb-9c35-1fcb43251892.png" width=500/>

```
                      Asset       Size  Chunks                          Chunk Names
           Github.bundle.js   12.8 KiB       5  [emitted]               Github
            Issue.bundle.js    431 KiB       6  [emitted]        [big]  Issue
Issue.bundle.js.LICENSE.txt  221 bytes          [emitted]               
        IssueList.bundle.js   12.7 KiB       7  [emitted]               IssueList
       NewProject.bundle.js   66.8 KiB       8  [emitted]               NewProject
      ProjectList.bundle.js   12.7 KiB       9  [emitted]               ProjectList
          Setting.bundle.js      8 KiB      10  [emitted]               Setting
          SiginIn.bundle.js   8.88 KiB      11  [emitted]               SiginIn
          SiginUp.bundle.js   6.33 KiB      12  [emitted]               SiginUp
                  bundle.js    268 KiB      13  [emitted]        [big]  main
      bundle.js.LICENSE.txt   1.17 KiB          [emitted]               
                favicon.ico   14.7 KiB          [emitted]               
                 index.html  312 bytes          [emitted]
```


### To Be Continued...



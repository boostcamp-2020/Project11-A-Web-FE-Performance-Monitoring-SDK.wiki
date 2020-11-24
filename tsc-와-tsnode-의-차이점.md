### Q. ts-node 와 tsc 차이점 ? !

`ts-node` : 빌드된 파일이 없다  / entry point 부터 의존성을 찾아가면서 차례로 빌드한다 / 그리고 ts-node 가 tsc 보다 더 빠르다! 
`tsc` 는 빌드된 파일이 있다. / 전체 파일을 빌드한다 

결론 : 개발할 때는 ts-node / production 에서는 tsc를 쓰자! ( 아래 링크 ) 

[Question: How does ts-node is faster than tsc? What are the trade-offs? · Issue #695 · TypeStrong/ts-node](https://github.com/TypeStrong/ts-node/issues/695)
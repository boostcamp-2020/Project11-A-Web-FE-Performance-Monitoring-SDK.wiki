# PM2

&nbsp;

| 1. [개요](#1-개요) <br>2. [프로젝트에서](#2-프로젝트에서)<br>3. [출처](#4-출처)|
| -------- |


## 1. 개요

![](https://i.imgur.com/bT3ZPU8.jpg)
 
> pm2.io 의 첫 화면

&nbsp;pm2 는 Node.js 로 만들어진 Application 을 지원하는 곳에 특화 되어있는 프로세스 관리자입니다. ( 또한, 다른 프로그램도 사용할 수 있다고 합니다. ) 서비스를 계속 이어갈 수 있게하고, Monitor 를 통해서 상태를 체크할 수 있는 기능을 가지고 있으며, 클러스터 모드로 여러 쓰레드에 사용할 수 있게 해줍니다.

### 1-1. 사용법
```
$ pm2 start server.js
```
&nbsp;다음과 같이 Application 의 서비스를 시작할 수 있습니다.
npm 을 이용해서 사용한다면, ( npm start 명령어로 시작한다면 )
```
$ pm2 start npm -- start
```
이렇게 시작하면 됩니다.

![](https://i.imgur.com/JGs3tB0.png)
```
$ pm2 list
```
&nbsp;현재 Application 의 동작들을 쉽게 확인할 수 있습니다.

```
$ pm2 stop     <app_name|namespace|id|'all'|json_conf>
$ pm2 restart  <app_name|namespace|id|'all'|json_conf>
$ pm2 delete   <app_name|namespace|id|'all'|json_conf>
```
&nbsp;다음과 같은 명령어들로 Application 들을 조작할 수 있습니다.  

```
$ pm2 start api.js -i <processes>
```
&nbsp; 클러스터 모드를 지원해서 Node.js Load Balancing & Zero Downtime Reload 을 지원합니다. 그럼으로 다중 프로세서로 시작할 수 있음으로, 더 높은 performance 을 보여줍니다.

```
$ pm2 reload all
```
pm2에서는 Zero Downtime Reload 으로써, 어떤한 DownTime 없이 업데이트를 해준다고 합니다.

### 1-2. 클러스터 모드

1. PM2 - Cluster mode는 Node.js - Cluster module을 통해 작동합니다.
2. Node.js Cluster module은 Node.js에서 멀티코어 시스템을 이용할 수 있도록 Port를 공유하는 Child process를 생성합니다.
3. 요청을 Parent process가 받은 후 Child process들에 재분배합니다.
4. 각 Child process는 각각의 V8에서 작동하므로, Node 인스턴스를 더 띄운 것과 같이 동작합니다.
5. 인메모리에 의존하지 않는 프로그램을 만들면 위와 같은 확장에 더 용이합니다.

pm2 cluster mode에서는 session이나 websocket이 동작 하지 않는다. (출처: https://lahuman.jabsiri.co.kr/220)


## 2. 프로젝트에서

- **사용한 이유** : 일단 우리가 사용하는 서버의 최대 효율을 사용하기 위해 만들었으며, 리눅스 환경에서 서버의역활을 하는 node.js application 이 무중단으로 서비스하기 위해서, 사용했습니다. 

---

- ** 클러스터링을 사용했을 때와 사용안했을 때의 차이 ** : 테스트 툴인 Artillery 를 이용해서 실험해 보았습니다.

```
그냥 node 에서 돌릴때
Summary report @ 18:36:42(+0900) 2020-11-27
  Scenarios launched:  10000
  Scenarios completed: 10000
  Requests completed:  10000
  Mean response/sec: 356.25
  Response time (msec):
    min: 72.8
    max: 9948.3
    median: 8895.5
    p95: 9803.9
    p99: 9905.3
  Scenario counts:
    Message Throw Test: 10000 (100%)
  Codes:
    200: 10000
```

``` 
PM2 프로세스 한개 일 때
Summary report @ 18:03:33(+0900) 2020-11-27
  Scenarios launched:  10000
  Scenarios completed: 10000
  Requests completed:  10000
  Mean response/sec: 359.84
  Response time (msec):
    min: 55.1
    max: 9550.5
    median: 8545.4
    p95: 9395.9
    p99: 9519.9
  Scenario counts:
    Message Throw Test: 10000 (100%)
  Codes:
    200: 10000
    
```

```
PM2 클러스터링 모드로 프로세스가 4개일 때
Summary report @ 18:06:38(+0900) 2020-11-27
  Scenarios launched:  10000
  Scenarios completed: 10000
  Requests completed:  10000
  Mean response/sec: 513.87
  Response time (msec):
    min: 3.7
    max: 187.5
    median: 6.7
    p95: 41.5
    p99: 98.5
  Scenario counts:
    Message Throw Test: 10000 (100%)
  Codes:
    200: 10000

```
다음과 같이 성능 향상을 보았다 !


---

## 3. 출처
- https://pm2.io/
- https://www.npmjs.com/package/pm2
- https://engineering.linecorp.com/ko/blog/pm2-nodejs/
- https://short-term.tistory.com/6
![https://i.imgur.com/jotM7Pq.png](https://i.imgur.com/jotM7Pq.png)

## 3줄 요약

- got은 다운수에 비해 추천수는 낮음
- axios는 유명해서 익숙하며, 빌드시 가장 작은 사이즈를 가짐
- 개인적으로 superagent가 맘에 듦

# 도입부

![https://i.imgur.com/m1boCnV.png](https://i.imgur.com/m1boCnV.png)

- got의 다운수에 비해 추천수는 제일 낮다.
- axios는 Object형식을 인자로 받는다.
- superagent는 Object형식을 최대한 지양한다.

# 코드 비교

```jsx
axios.get('/user', {
    params: {
      ID: 12345
    }
  })
  .then(function (response) {
    console.log(response);
  })
  .catch(function (error) {
    console.log(error);
  })
  .then(function () {
    // always executed
  });
```

```jsx
const superagent = require('superagent');
 
// callback
superagent
  .post('/api/pet')
  .send({ name: 'Manny', species: 'cat' }) // sends a JSON post body
  .set('X-API-Key', 'foobar')
  .set('accept', 'json')
  .end((err, res) => {
    // Calling the end function will send the request
  });
 
// promise with then/catch
superagent.post('/api/pet').then(console.log).catch(console.error);
 
// promise with async/await
(async () => {
  try {
    const res = await superagent.post('/api/pet');
    console.log(res);
  } catch (err) {
    console.error(err);
  }
})();
```

- Axios는 get, post, put등 함수 하나에 모든 인자를 넘겨받도록 설계됨
- superagent는 필요한 요소가 있으면 함수형 언어처럼 이어받도록 구성됨.

# Axios와 다른 superagent의 요소

## API 분리

```jsx
const nocache = require('superagent-no-cache');
const superagent = require('superagent');
const prefix = require('superagent-prefix')('/static');
 
superagent
  .get('/some-url')
  .query({ action: 'edit', city: 'London' }) // query string
  .use(prefix) // Prefixes *only* this request
  .use(nocache) // Prevents caching of *only* this request
  .end((err, res) => {
    // Do something
  });
```

- 필요한 요소가 있다면 직접 깔아서 추가하는 형식
- 쿠키를 원하지 않을때 보내지 않는 기능이 자체적으로 있음

```jsx
var request = require('superagent');
 
require('superagent-auth-bearer')(request);
 
request
  .get('/')
  .authBearer('XvWjkh54rs53HmNlKg165DfE')
  .end(function(err,res) {
    ...
  });
```

- authToken 같은경우 API가 따로 구현되어있다.
- end대신 await를 사용가능하다.
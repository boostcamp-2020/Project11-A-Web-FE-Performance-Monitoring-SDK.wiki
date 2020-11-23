[Mongoose v5.10.15: Getting Started](https://mongoosejs.com/docs/index.html)

1. mongoose 설치 

```jsx
$ npm install mongoose --save
```

2. db 연결 ( test db 에 연결해보자! )

```jsx
// getting-started.js
const mongoose = require('mongoose');
mongoose.connect('mongodb://localhost/test', {useNewUrlParser: true});

const db = mongoose.connection;
// connection error 탐지! 
db.on('error', console.error.bind(console, 'connection error:'));
db.once('open', function() {
  // we're connected!
});
```

cf) schema 와 populate 

→ nosql 은 테이블과 join 이 없는 DB 이지만, 몽구스는 그 기능을 부활시켜 버렸다. 

schema : DB 에 다큐먼트를 넣을 때 값과 타입, 그리고  필드 검사 

populate : SQL 의 join 과 비슷한 기능을 흉내내 준다. 

Q. 왜 부활시켰징??! 

A. 몽고DB 를 사용하다보면 schema 와  join 이 필요한 순간이 있다.. ㅠ 그래서 편하게 사용하기 위해 추가하였다. 

Q. 또 몽구스의 좋은점!! 

A. 프로미스와 콜백을 자유자재로 전환할 수 있당!! / node 의 공식 비동기 API 가 Promise 처럼 되어있고, mongo DB 는 콜백 기반이기 때문에 사용하기 불편한 점이 있었다. 하지만 mongoose 는 자유자재로 지원한다! 

3. 스키마 설정 

```jsx
const kittySchema = new mongoose.Schema({
  name: String
});
```

4. Model 로 우리 스키마를 컴파일링 시키쟝!  ( 참고로 Model 은 document 를 만들 수 있는 class )

```jsx
const Kitten = mongoose.model('Kitten', kittySchema);
const silence = new Kitten({ name: 'Silence' });
console.log(silence.name); // 'Silence'
```

5.  Document 에 Method 도 넣을 수 있다!! 

→ method 는 model 에 컴파일링 시키기 전에 넣어야함 주의

```jsx

kittySchema.methods.speak = function () {
  const greeting = this.name
    ? "Meow name is " + this.name
    : "I don't have a name";
  console.log(greeting);
}

const Kitten = mongoose.model('Kitten', kittySchema);
```

Method 사용처? 

```jsx
userSchema.methods.comparePassword = function(pw ,cb)  {
  if (this.password === pw) {
    cb(null, true);
  } else {
    cb('password 불일치');
  }
};

// 나중에 user 다큐먼트를 받게 되면
user.comparePassword('비밀번호', function(err, result) {
  if (err) {
    throw err;
  }
  console.log(result);
});
```

→ 요렇게 직접 비밀번호가 일치하는지 코드 짤 필요 없이 userSchema에 정의한 메소드로 사용할 수 있다. 다큐먼트가 아닌 모델이나 쿼리에 직접 method 를 붙일 수도 있다! 

```jsx
userSchema.statics.findByPoint = function(point) {
  return this.find({ point: { $gt: point } });
};
userSchema.query.sortByName = function(order) {
  return this.sort({ nickname: order });
};

Users.findByPoint(50).sortByName(-1);
```

→ pre, post / pre는 특정 동작 이전/ post는 특정 동작 이후!! 

```jsx
userSchema.pre('save', function(next) {
  if (!this.email) { // email 필드가 없으면 에러 표시 후 저장 취소
    throw '이메일이 없습니다';
  }
  if (!this.createdAt) { // createdAt 필드가 없으면 추가
    this.createdAt = new Date();
  }
  next();
});
userSchema.post('find', function(result) {
  console.log('저장 완료', result);
});
```

→ 요렇게 훅을 걸수도 있음 

마지막으로 mongodb 에 save 하자! 

```jsx
fluffy.save(function (err, fluffy) {
    if (err) return console.error(err);
    fluffy.speak();
  });
```
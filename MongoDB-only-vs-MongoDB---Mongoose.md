### MongoDB only vs MongoDB + Mongoose
 > MongoDB를 처음 사용하는데 Mongoose를 같이 사용해도 괜찮을까? MongoDB가 더 헷갈려지지는 않을까?
 > 
 - collection 을 생성할 때 Sequelize와 같이 모델을 만들어 사용한다.
 - MongoDB는 모든언어 (java, python 등)에 대한 문서가 있어서 그 문서를 참고하여 javascript에서 사용하기 편하게 만든것이 Mongoose이다.
 - typescript 와 같이 사용하기에 mongoose 가 더 편한 거 같다
 - Sequelize처럼 Collections마다 변수가 있어서 new db.user({name: 'Santry'})와 같이 쉽게 선언 가능
 - MongoDB의 경우 mysql2처럼 해당 쿼리를 그대로 넣어 사용해야 한다.
 
 -> SDK를 class 써서 Server도 SDK와 일관성이 있게 구현할 수 있을 거 같다.
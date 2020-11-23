### 어떤 server를 쓸 것인가 

pm2 clustering : stateless 하게 만드는게 중요함.( 서버에 변수를 못씀 ?!/ state 를 저장할 수 없음 ) -> Session을 사용하지 않고 token 을 이용해서 하는 login 으로 해야할 거 같다.
 -> core 8개 8GB ram vs core 4개 16GB ram 
 -> Quad-core, 8GB ram 낙찰 (석민아 고마워~ )
 석민의 생각 : 처음부터 좋은 서버를 빌려서 ㅎㅎ 성능을 높여보쟈!! 낮은 성능에서 돌아가는건 스트레스 테스트로 가능!
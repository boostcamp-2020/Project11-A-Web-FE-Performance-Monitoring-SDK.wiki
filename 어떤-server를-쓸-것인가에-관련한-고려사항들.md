### pm2 clustering에 따라 login에 고려해야할 점
- pm2 clustering 을 하기 위해서는 stateless 하게 만드는 것이 중요함.<br>
→ Session을 사용하지 않고 token을 이용한 login을 구현할 필요가 있음

### 어떤 server를 쓸 것인가
- core 8개 8GB RAM vs core 4개 16GB RAM <br>
→ core 8개 8GB RAM 
처음부터 좋은 서버를 빌려서 성능을 높여보자! 낮은 성능에서 돌아가는지 여부는 스트레스 테스트로 확인

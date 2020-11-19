### SDK
1. core ( 함께 ) [ 1 ]<br>
    1-1. init<br>
    1-2. captureMessage<br>
    1-3. captureError<br>
    1-4. Error level 설정 ( 차후 )<br>
2. react<br>
    2-1. 로그인 유저 정보 보내기<br>
    2-2. Click event 수집 ( 차후 )<br>
3. express<br>
    3-1. request,response 저장하기 ( 차후 )<br>
4. Test Code ( 각 마일스톤별로 이슈 생성 및 테스트 )<br>
### Backend<br>
1. DataBase [ 1 ]<br>
    1-1. 기본 연결 및 제공 함수<br>
    1-2. refactoring<br>
2. User<br>
    2-1. local-login / 토큰 <br>
    2-2. Signup<br>
    2-3. 메일 중복확인 기능<br>
    2-4. (Optional) OAuth (google or github)<br>
    2-5. 권한 체크<br>
3. SDK 전용 [ 1 ]<br>
    3-1. captureMessage<br>
    3-2. captureError<br>
    3-3. dsn 발급 (project id와 owner정보가 담긴 토큰)<br>
    3-4. 토큰확인 middleware<br>
4. Project<br>
    4-1. 프로젝트 목록 불러오기<br>
    4-2. 프로젝트 생성<br>
5. Issue<br>
    5-1. 특정 에러 Level 발생시 메일 또는 슬랙 알림 (슬랙알림일 경우 데이터베이스에 슬랙정보도 추가, 슬랙 OAuth연결)<br>
6. Comment<br>
7. Event<br>
8. Test Code(각 마일스톤별로)<br>
9. Artillery 성능 테스트 ( 각 마일스톤별로 이슈 생성 및 테스트 )<br>
10. pm2<br>
    10-1. pm2 로 배포<br>
    10-2. pm2 클러스터링<br>
### Frontend<br>
1. 로그인<br>
    1-1. input form + Button + Validation<br>
    1-2. BackEnd 통신 및 localToken 저장   <br>
2. 회원가입 페이지 <br>
    2-1. input form + Button + Validation<br>
    2-2. 이메일 인증 <br>
3. 프로젝트 목록 페이지 
4. 프로젝트 설정 (생성) 페이지
5. 이슈 목록 페이지<br>
    5-1. 이슈 sort<br>
    5-2. 이슈 검색<br>
6. 이슈 상세 페이지 <br>
    6-1. Error 브라우저, 유형 별로 필터링, 그룹화 <br>
    6-2. 시각화 (그래프 또는 차트)<br>
    6-3. call stack 시각화<br>
7. 브라우저 대응 
8. 웹팩 최적화 설정
9. nginx 설정, 배포
10. Test Code ( 각 마일스톤별로 이슈 생성 및 테스트 )


**메인**

GET /index 메인페이지를 호출한다.

**로그인**

GET /login 로그인 페이지를 호출한다.
POST /login 로그인한다.

**회원가입**

GET /signup 회원 가입 페이지를 호출한다.
POST /signup 사용자를 생성한다.

**마이페이지**

GET /users/{id} id를 갖는 사용자의 마이페이지 조회한다.
DELETE /users/{id} 사용자 회원탈퇴

**마이페이지 - 지난 평가보기페이지**

GET /users/{id}/closet 지난 평가를 모두 볼수있는 페이지를 호출한다

PUT /users/{user.id}/{wear.id}  지난 평가를 수정할 수 있다.

DELETE /users/

**추천페이지**

GET	/users/today-wear 사용자별 오늘의 추천 페이지 조회
POST	/users/today-wear 추천룩 그대로 저장한다.

**룩저장하기페이지**

GET  /users/wear사용자가 룩을 지정할 수 있는 페이지를 호출한다.
POST /users/wear사용자가 지정한 룩을 저장한다.

**지난룩페이지**
GET     /users/last-wear지난 룩을 평가하기 페이지 조회
POST	/users/last-wear	지난 룩을 평가하기 버튼을 눌러 저장한다.


API 개발중...
https://localhost:8088/swagger-ui.html#/ (배포후 변경예정..)
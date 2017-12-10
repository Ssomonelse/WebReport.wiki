# 프로젝트에는 다음과 같은 기능이 있습니다.
1. 학기별 이수 학점 조회
2. 이수 구분별 학점 조회
3. 수강 신청하기
4. 수강 신청 조회
5. 로그인 및 로그아웃

# kr.ac.hansung.controller
Controller라는 annotation이 붙으며 DB에 접근하기 위해 Service를 호출합니다.
## CreditController.java
학기별 이수 학점 조회와 링크를 눌렀을 경우 교과목 리스트가 나오는 부분, 이수 구분별 학점 조회를 처리하는 Controller입니다.
교과목 리스트가 나오는 부분에서는 링크를 눌렀을 때 Controller로 year(연도)와 division(학기)를 Parameter로 넘겨주었습니다.
## EnrolmentController.java
폼에서 입력받은 데이터를 검증을 통해 새로운 과목을 등록하는 부분과 조회를 하는 부분이 있는 Controller입니다.
뷰에서 접근하기 위해 초기에 model.addAttribute("classInfo", new ClassInfo()); 를 넣어줍니다.
## HomeController.java
처음 앱에 들어왔을 때 home.jsp 뷰로 값을 넘기는 Controller입니다.
## LoginController.java
로그인 시 DB에서 아이디와 비밀번호 정보를 확인해 뷰에 에러 등 정보를 넘겨주는 Controller입니다.

# kr.ac.hansung.service
CreditService.java 와 EnrolmentService.java 두 개가 있으며 Service annotation이 붙습니다.
Controller에서 호출받아 CreditDAO와 EnrolmentDAO에 접근 합니다.

# kr.ac.hansung.dao
CreditDAO.java와 EnrolmentDAO.java 두 개가 있으며 상황에 알맞게 query문을 통해 DB에서 원하는 데이터를 가져옵니다.

# kr.ac.hansung.model
ClassInfo.java 가 있으며 교과목에 대한 모든 정보를 넣고 뺄 수 있는 model입니다.

***

**폼에서 한글 입력을 받았을 때 한글이 깨지는 현상을 방지 하기위해 login에서 인증을 받기 위한 필터 앞에 utf-8로 변환해주는 필터를 하나 더 넣었습니다. view에서는 중간에 자바 표현식을 안쓰고 모두 taglib를 썼으며 모든 페이지에서 로그아웃 기능을 넣기 위해 모든 페이지에 토큰을 전달하고 로그아웃 버튼을 눌렀을 경우 반납합니다. 또한 수강 신청을 했을 경우 추가신청이 가능하고 신청도중 현재 신청상황을 넣었으며 실제 수강신청 페이지처럼 구현하기 위해 노력했습니다.**
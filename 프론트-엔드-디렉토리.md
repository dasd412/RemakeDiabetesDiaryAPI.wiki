colorlib 에서 가져온 템플릿 파일들은 제외한다.

```
|   application-local.properties [local profile일 때 실행된다. 실제 개발에 사용]
|   application-real.properties [운영중인 aws에서 실행된다.]
|   application-test.properties [test profile일 때 실행된다. 테스트할 때 사용]
|   application.properties [배포 이전에 사용되었던 properties]
|
+---static
|   |   favicon.ico
|   |
|   +---css
|   |   +---calendar
|   |   |       calendar.css
|   |   |
|   |   +---chart
|   |   |       chartMenu.css
|   |   |
|   |   +---login
|   |   |       joinForm.css
|   |   |       loginForm.css
|   |   |
|   |   +---post
|   |   |       post.css
|   |   |
|   |   +---update_delete
|   |   |       update_delete.css
|   |   |
|   |   \---whole
|   |           chartContainer.css
|   |           form.css
|   |           h1.css
|   |           modal.css
|   |           toggle.css
|   |
|   +---js
|   |   +---auth
|   |   |       findInfo.js [아이디 찾기, 비밀 번호 찾기]
|   |   |       login.js [로그인 폼 처리]
|   |   |       signup.js [회원가입 폼 처리]
|   |   |
|   |   +---calendar [달력 화면]
|   |   |       calendar.js [구글링 코드]
|   |   |       calendarSchedule.js 
|   |   |       formatter.js [구글링 코드]
|   |   |       stringBuffer.js [구글링 코드]
|   |   |
|   |   +---chart
|   |   |       average.js [평균 혈당]
|   |   |       bloodSugar.js [식사 혈당]
|   |   |       fastingPlasmaGlucose.js [공복 혈당]
|   |   |       foodBoard.js [음식 게시판]
|   |   |
|   |   +---post
|   |   |       post.js [일지 작성 폼]
|   |   |
|   |   \---update_delete
|   |           update_delete.js [일지 수정 및 삭제 폼]
|   |
|   +---sidebar-07
|   |
|   \---vendor

|
\---templates
    |   index.mustache [대문 화면]
    |
    +---calendar
    |       calendar.mustache [달력 화면]
    |
    +---chart
    |       average.mustache [평균 혈당 화면]
    |       bloodSugar.mustache [식사 혈당 화면]
    |       chartMenu.mustache [차트 메뉴 화면]
    |       fastingPlasmaGlucose.mustache [공복 혈당 화면]
    |       foodBoard.mustache [음식 게시판 화면]
    |
    +---error [에러 페이지]
    |       400.mustache
    |       403.mustache
    |       404.mustache
    |       405.mustache
    |       415.mustache
    |       500.mustache
    |
    +---layout [Mustache 레이아웃]
    |       footer.mustache [공통 javascript]
    |       header.mustache [공통 css 및 jquery]
    |       layout.mustache [공통 화면 레이아웃]
    |
    +---login
    |       joinForm.mustache
    |       loginForm.mustache
    |
    \---post
            post.mustache
            update-delete.mustache
```
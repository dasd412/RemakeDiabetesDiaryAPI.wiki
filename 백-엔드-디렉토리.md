대부분의 DTO는 제외한다. [2022-02-13 기준]

```
|   Application.java [어플리케이션 진입점]
|
+---config [설정 디렉토리]
|   |   QueryDSLConfiguration.java 
|   |   SecurityConfig.java
|   |   WebMvcConfig.java
|   |
|   \---security [스프링 시큐리티]
|       |   ByCryptConfig.java
|       |   LoginFailHandler.java
|       |
|       +---auth [form login 방식에 쓰임]
|       |       PrincipalDetails.java
|       |       PrincipalDetailsService.java
|       |
|       \---oauth [OAuth login 방식에 쓰임]
|           |   PrincipalOAuth2UserService.java
|           |
|           \---provider [OAuth 제공 회사 정보]
|                   FaceBookUserInfo.java
|                   GitHubUserInfo.java
|                   GoogleUserInfo.java
|                   OAuth2UserInfo.java
|
+---controller [컨트롤러]
|   |   ApiError.java [rest 요청 중 예외 발생 시 wrapping]
|   |   ApiResult.java [API 응답할 때 wrapping]
|   |   GlobalControllerAdvice.java [컨트롤러들에 공통 세션 정보 담아주는 어드바이스]
|   |   GlobalExceptionHandler.java  [예외 발생 시 에러 페이지 보여주는 어드바이스]
|   |   LayoutAdvice.java [Mustache Layout 적용 어드바이스]
|   |
|   +---diary [Security 적용 이전에 사용되었던 패키지. @depreciated]
|   |   |   DiaryFindRestController.java
|   |   |   DiarySaveRestController.java
|   |   |   DiaryUpdateDeleteRestController.java
|   |   |
|   |   +---diabetesdiary [DTO 제외 ]
|   |   +---diet [DTO 제외]
|   |   +---food [DTO 제외]
|   |   \---writer [DTO 제외]
|   |
|   +---exception [컨트롤러 예외]
|   |       DuplicateEmailException.java
|   |       DuplicateException.java
|   |       DuplicateUserNameException.java
|   |
|   +---index [대문 뷰]
|   |       IndexController.java
|   |
|   \---security [Security 적용 이후 사용되는 패키지.]
|       |   FoodListSize.java [일지 작성 시 최대 음식 저장 개수를 나타냄.]
|       |   LoginController.java 
|       |   LoginRestController.java
|       |
|       +---domain_rest [Security가 적용된 rest controller]
|       |   |   SecurityChartRestController.java
|       |   |   SecurityDiaryRestController.java
|       |   |
|       |   \---dto
|       |       +---chart
|       |       |
|       |       \---diary
|       |
|       +---domain_view [Security가 적용된 view controller]
|       |   |   CalendarFormController.java
|       |   |   ChartFormController.java
|       |   |   DiaryFormController.java
|       |   |   FoodPageMaker.java [페이지 번호 출력 처리]
|       |   |   FoodPageVO.java [음식 게시판 검색 조건]
|       |   |
|       |   \---dto
|       |
|       \---writer
|               UserJoinRequestDTO.java [회원 가입 요청]
|
+---domain [JPA Entity 관련]
|   \---diary
|       |   EntityId.java [Entity id wrapper]
|       |   InequalitySign.java [음식 게시판에서 '부등호'를 나타내는 Enum]
|       |
|       +---diabetesDiary
|       |       DiabetesDiary.java [엔티티]
|       |       DiabetesDiaryId.java [복합키 클래스]
|       |       DiaryRepository.java 
|       |       DiaryRepositoryCustom.java [Querydsl 인터페이스]
|       |       DiaryRepositoryImpl.java 
|       |
|       +---diet
|       |       Diet.java [엔티티]
|       |       DietId.java [복합키 클래스]
|       |       DietRepository.java 
|       |       DietRepositoryCustom.java [Querydsl 인터페이스]
|       |       DietRepositoryImpl.java 
|       |       EatTime.java [식사 시간 Enum]
|       |
|       +---food
|       |       AmountUnit.java [수량 단위 Enum]
|       |       Food.java [엔티티]
|       |       FoodId.java [복합키 클래스]
|       |       FoodRepository.java 
|       |       FoodRepositoryCustom.java [Querydsl 인터페이스]
|       |       FoodRepositoryImpl.java
|       |
|       \---writer
|               Role.java [인증 권한 enum]
|               Writer.java [엔티티]
|               WriterRepository.java
|               WriterRepositoryCustom.java [Querydsl 인터페이스]
|               WriterRepositoryImpl.java
|
\---service
    +---domain
    |       FindDiaryService.java [조회 로직 담당 서비스]
    |       SaveDiaryService.java [저장 로직 담당 서비스]
    |       UpdateDeleteDiaryService.java [수정 및 삭제 로직 담당 서비스]
    |
    \---security
            WriterService.java [security 적용 이후 회원 가입 서비스]

```
참고로 위 트리는 cmd에서 tree /f /a 명령어를 입력하면 얻을 수 있다.
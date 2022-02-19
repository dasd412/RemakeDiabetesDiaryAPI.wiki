 [2022-02-19 기준]

```
|   Application.java [어플리케이션 진입점]
|
+---config [@Configuration 클래스]
|   |   QueryDSLConfiguration.java
|   |   SecurityConfig.java
|   |   WebMvcConfig.java
|   |
|   \---security [스프링 시큐리티]
|       |   AuthenticationExceptionJudge.java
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
|                   OAuth2UserInfoFactory.java
|
+---controller
|   |   ApiError.java [rest 요청 중 예외 발생 시 wrapping]
|   |   ApiResult.java
|   |   GlobalControllerAdvice.java [컨트롤러들에 공통 세션 정보 담아주는 어드바이스]
|   |   GlobalExceptionHandler.java  [예외 발생 시 에러 페이지 보여주는 어드바이스]
|   |   LayoutAdvice.java [Mustache Layout 적용 어드바이스]
|   |
|   +---exception
|   |       DuplicateEmailException.java
|   |       DuplicateException.java
|   |       DuplicateUserNameException.java
|   |
|   +---index [대문 뷰]
|   |       IndexController.java
|   |
|   +---security [Security 적용 이후 사용되는 패키지.]
|   |   |   FoodListSize.java [일지 작성 시 최대 음식 저장 개수를 나타냄.]
|   |   |   LoginController.java
|   |   |   LoginRestController.java
|   |   |
|   |   +---domain_rest [Security가 적용된 @RestController]
|   |   |   |   SecurityChartRestController.java
|   |   |   |   SecurityDiaryRestController.java
|   |   |   |
|   |   |   \---dto
|   |   |       +---chart
|   |   |       |       FindAllBloodSugarDTO.java
|   |   |       |       FindAllFpgDTO.java
|   |   |       |       FindAverageAllDTO.java
|   |   |       |       FindAverageBetweenDTO.java
|   |   |       |       FindBloodSugarBetweenDTO.java
|   |   |       |       FindFpgBetweenDTO.java
|   |   |       |       FoodBoardDTO.java
|   |   |       |
|   |   |       \---diary
|   |   |               DiaryListBetweenTimeDTO.java
|   |   |               SecurityDiaryPostRequestDTO.java
|   |   |               SecurityDiaryPostResponseDTO.java
|   |   |               SecurityDiaryUpdateDTO.java
|   |   |               SecurityDiaryUpdateResponseDTO.java
|   |   |               SecurityFoodDTO.java
|   |   |               SecurityFoodForUpdateDTO.java
|   |   |
|   |   +---domain_view [Security가 적용된 @Controller]
|   |   |   |   CalendarFormController.java
|   |   |   |   ChartFormController.java
|   |   |   |   DiaryFormController.java
|   |   |   |   FoodPageMaker.java [페이지 번호 출력 처리]
|   |   |   |   FoodPageVO.java [음식 게시판 검색 조건]
|   |   |   |
|   |   |   \---dto
|   |   |           PostForUpdateDTO.java
|   |   |
|   |   \---writer
|   |           UserJoinRequestDTO.java [회원 가입 요청]
|   |
|   \---without_security [Security 적용 이전에 사용되었던 패키지. @depreciated]
|       |   DiaryFindRestController.java
|       |   DiarySaveRestController.java
|       |   DiaryUpdateDeleteRestController.java
|       |
|       \---dto
|           +---diabetesdiary
|           |       DiabetesDiaryFindResponseDTO.java
|           |       DiabetesDiaryRequestDTO.java
|           |       DiabetesDiaryResponseDTO.java
|           |       DiaryDeleteResponseDTO.java
|           |       DiaryFetchResponseDTO.java
|           |       DiaryListBetweenTimeRequestDTO.java
|           |       DiaryListFindResponseDTO.java
|           |       DiaryUpdateRequestDTO.java
|           |       DiaryUpdateResponseDTO.java
|           |
|           +---diet
|           |       DietDeleteResponseDTO.java
|           |       DietFindResponseDTO.java
|           |       DietListFindResponseDTO.java
|           |       DietRequestDTO.java
|           |       DietResponseDTO.java
|           |       DietUpdateRequestDTO.java
|           |       DietUpdateResponseDTO.java
|           |
|           +---food
|           |       FoodDeleteResponseDTO.java
|           |       FoodFindResponseDTO.java
|           |       FoodListFindResponseDTO.java
|           |       FoodRequestDTO.java
|           |       FoodResponseDTO.java
|           |       FoodUpdateRequestDTO.java
|           |       FoodUpdateResponseDTO.java
|           |
|           \---writer
|                   WriterFindResponseDTO.java
|                   WriterJoinRequestDTO.java
|                   WriterJoinResponseDTO.java
|
+---domain [JPA Entity 관련]
|   \---diary
|       |   BulkDeleteHelper.java [Bulk delete 전용 클래스]
|       |   EntityId.java [Entity id wrapper]
|       |   InequalitySign.java ['부등호'를 나타내는 Enum]
|       |   PredicateMaker.java [Querydsl predicate 제작 전용 클래스]
|       |
|       +---diabetesDiary
|       |       DiabetesDiary.java
|       |       DiabetesDiaryId.java [복합키 클래스]
|       |       DiaryRepository.java
|       |       DiaryRepositoryCustom.java
|       |       DiaryRepositoryImpl.java
|       |
|       +---diet
|       |       Diet.java
|       |       DietId.java [복합키 클래스]
|       |       DietRepository.java
|       |       DietRepositoryCustom.java
|       |       DietRepositoryImpl.java
|       |       EatTime.java [식사 시간 Enum]
|       |
|       +---food
|       |       AmountUnit.java [수량 단위 Enum]
|       |       Food.java [복합키 클래스]
|       |       FoodId.java
|       |       FoodRepository.java
|       |       FoodRepositoryCustom.java
|       |       FoodRepositoryImpl.java
|       |
|       \---writer
|               Role.java [인증 권한 enum]
|               Writer.java [복합키 클래스]
|               WriterRepository.java
|               WriterRepositoryCustom.java
|               WriterRepositoryImpl.java
|
+---service
|   +---domain
|   |       FindDiaryService.java [조회 로직 담당 서비스]
|   |       SaveDiaryService.java [저장 로직 담당 서비스]
|   |       UpdateDeleteDiaryService.java [수정 및 삭제 로직 담당 서비스]
|   |
|   \---security
|           WriterService.java [회원 가입 서비스]
|
\---util [static utility classes]
        DateStringConverter.java [ JSON 문자열 ->LocalDateTime 변환 유틸]
        DateStringJoiner.java [연도,월,일,시,분,초 문자열 -> 합침 ->  LocalDateTime 변환 유틸]
```
참고로 위 트리는 cmd에서 tree /f /a 명령어를 입력하면 얻을 수 있다.
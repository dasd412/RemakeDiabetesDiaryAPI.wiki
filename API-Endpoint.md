## Controller
+ IndexController
    + ` GET "/" ` -> 대문 화면
    + ` GET "" `  -> 대문 화면 

+ LoginController
    + `GET "/login-form" `
    + `GET "/join-form" `

+ CalendarFormController
    + `GET "/calendar" ` 

+ ChartFormController
    + `GET "/chart-menu" ` 
    + `GET "/chart-menu/chart/fasting-plasma-glucose" ` 
    + `GET "/chart-menu/chart/blood-sugar" ` 
    + `GET "/chart-menu/chart/average" ` 
    + `GET "/chart-menu/chart/food-board/list" ` 

+ DiaryFormController
    + `GET "/post" `
    + `GET "/update-delete/{diaryId}" `
    + `GET "/update-delete/404" ` [circular view path 해결용]



***
## REST Controller

+ LoginRestController
    + `POST "/signup/user" ` 

+ SecurityDiaryRestController
    + `POST "/api/diary/user/diabetes-diary" `
    + `PUT "/api/diary/user/diabetes-diary" `
    + `DELETE "/api/diary/user/diabetes-diary/{diaryId}" `
    + `GET "/api/diary/user/diabetes-diary/list" `

+ SecurityChartRestController
    + `GET "/chart-menu/fasting-plasma-glucose/all" ` 
    + `GET "/chart-menu/fasting-plasma-glucose/between" ` 
    + `GET "/chart-menu/blood-sugar/all" ` 
    + `GET "/chart-menu/blood-sugar/between" ` 
    + `GET "/chart-menu/average/all" ` 
   + `GET "/chart-menu/average/between" `
 
***
## 학습용

+ DiarySaveRestController (@depreciated)
    + `POST "api/diary/writer" `
    + `POST "api/diary/diabetes-diary" `
    + `POST "api/diary/diet" `
    + `POST "api/diary/food" `

+ DiaryFindRestController(@depreciated)
    + `GET "api/diary/ownere/diabetes-diary/{id}" `
    + `GET "api/diary/owner/{id}/diabetes-diary/list" `
    + `GET "api/diary/owner/{writerId}/diabetes-diary/{diaryId}" `
    + `GET "api/diary/owner/{writerId}/diabetes-diary/{diaryId}/with/relations" `
    + `GET "api/diary/owner/{writerId}/diabetes-diary/start-date/{startDate}/end-date/{endDate}" `
    + `GET "api/diary/owner/{writerId}/diabetes-diary/ge/{fastingPlasmaGlucose}" `
    + `GET "api/diary/owner/{writerId}/diabetes-diary/le/{fastingPlasmaGlucose}" `
    + `GET "api/diary/owner/{writerId}/diabetes-diary/{diaryId}/diet/list" `
    + `GET "api/diary/owner/{writerId}/diet/ge/{bloodSugar}/start-date/{startDate}/end-date/{endDate}" `
    + `GET "api/diary/owner/{writerId}/diet/le/{bloodSugar}/start-date/{startDate}/end-date/{endDate}" `
    + `GET "api/diary/owner/{writerId}/diet/ge/{bloodSugar}/eat-time/{eatTime}" `
    + `GET "api/diary/owner/{writerId}/diet/le/{bloodSugar}/eat-time/{eatTime}" `
    + `GET "api/diary/owner/{writerId}/diet/average" `
    + `GET "api/diary/owner/{writerId}/diet/{dietId}/food/list" `
    + `GET "api/diary/owner/{writerId}/diet/{dietId}/food/{foodId}" `
    + `GET "api/diary/owner/{writerId}/diet/ge/{bloodSugar}/food/names" `
    + `GET "api/diary/owner/{writerId}/diet/ge/average/food/names" `

+ DiaryUpdateDeleteRestController(@depreciated)
    + `PUT "api/diary/diabetes-diary" `
    + `DELETE "api/diary/owner/{writerId}/diabetes-diary/{diaryId}" `
    + `PUT "api/diary/diet" `
    + `DELETE "api/diary/owner/{writerId}/diabetes-diary/{diaryId}/diet/{dietId}" `
    + `PUT "api/diary/food" `
    + `DELETE "api/diary/owner/{writerId}/diabetes-diary/{diaryId}/diet/{dietId}/food/{foodId}" `
+ IndexController
    + ` GET "/" ` -> 대문 화면
    + ` GET "" `  -> 대문 화면 

+ CalendarFormController
    + `GET "/calendar" ` 

+ LoginController
    + `GET "/login-form" `
    + `GET "/join-form" `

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
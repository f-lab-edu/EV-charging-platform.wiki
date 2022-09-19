이 문서에서는 API에 대해 간단한 설명만 작성하였으며 자세한 정보는 추후 작성 예정인 Swagger 문서를 확인해주세요.

# Users 
- 사용자 등록: `POST` `api/v1/users`
- 사용자 조회: `GET` `api/v1/users/{id}`
- 사용자 정보 수정: `PATCH` `api/v1/users/{id}`
- 사용자 삭제: `DELETE` `api/v1/users/{id}`
- 이메일 중복 체크: `GET` `api/v1/email/check`

# Cards 
- 카드 등록: `POST` `api/v1/cards`
- 카드 조회: `GET` `api/v1/cards`
- 카드 정보 수정: `PATCH` `api/v1/cards/{id}`
- 카드 삭제: `DELETE` `api/v1/cards/{id}`
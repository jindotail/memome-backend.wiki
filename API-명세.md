## Auth

### POST `/api/auth/signup`

회원가입 api

**request**

```json
{
	"id": "jindo12",
	"password": "1234asd@",
	"nickname": "진도",
	"passwordQuestion": "고양이 이름",
	"passwordAnswer": "나비"
}
```

상태 코드

- 성공: 201
- 실패
    - 400: 이미 존재하는 아이디
    - 400: 글자수를 만족하지 않은 경우
    - 글자수 검증
        - 아이디 3 ~ 10
        - 닉네임 3 ~ 20
        - 비밀번호 1 ~ 10
    - 400: 아이디가 alphanumeric하지 않은 경우

### POST `/api/auth/login`

로그인 api

**request**

```
{
	"id": "jindo12",
	"password": "1234asd@"
}
```

**cookies**

```
{
  "accessToken": "eyJhbGciOi...",
  "refreshToken": "eyJhbGciOi...",
}
```

- 성공: `200`
- 실패
    - `401`: 아이디나 비밀번호가 잘못된 경우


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

### POST `/api/auth/logout`

로그아웃 api

- 쿠키에 있는 accessToken과 refreshToken을 없앤다

**request**

- 없음

**response**

- 성공: 200

### POST `/api/auth/token`

Access Token 발급 api

- Refresh Token이 유효하다면 Access Token을 재발급 받는다
- Refresh Token도 만료됐다면 401 에러를 내뱉는다

**request**

```
{
	"id": "jindo12"
}
```

**cookies**

- 성공 `200`
    
```
{
	"accessToken": "eyJhbGciOi...",
}
```
    
- 실패 `401`
- refresh token도 만료돼서 access token을 재발급 받을 수 없는 경우
    
```
{
	"error": "토큰이 만료되었습니다"
}
```

### POST `/api/auth/change_password`

비밀번호 변경 api

- 비밀번호 토큰인 `passwordToken`가 존재해야 비밀번호를 변경할 수 있다

**request**

- password에 변경할 비밀번호를 보내준다

```json
{
	"id": "jindo12",
	"password": "1234asd@2"
}
```

**response**

- 성공 `200`
    - 성공한 경우 `passwordToken`는 제거된다
- 실패 `401`
    - 토큰이 만료된 경우
    
```
{
	"error": "토큰이 만료되었습니다"
}
```
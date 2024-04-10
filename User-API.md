# User

### GET `/api/user/:id`

사용자 정보 들고오기 api

EX) `/api/user/jindo12`

**request**

- 없음

**response**

```json
{
	"id": "jindo12",
	"nickname": "진도",
	"theme": {
		"id": 1,
		"backgroundColor": {
			"start": "#dfe8ff",
			"middle": "#f3c6f1",
			"end": "#ffcfd1"
		},
		"commentColor": {
			"start": "#eb93f7",
			"end": "#d398fd"
		}
	}
}
```

- 성공: 200
- 실패
    - 400: 존재하지 않는 사용자 id를 요청한 경우

### DELETE `/api/user/:id`

사용자 삭제 api

EX) `/api/user/jindo12`

**request**

- 없음

**response**

- 성공: 200
- 실패
    - 401: 토큰이 만료된 경우
    - 400: 존재하지 않는 id를 보내는 경우

### GET `/api/user/random?count={count}`

랜덤 사용자 들고오기 api

count만큼의 랜덤 유저 id, idx를 들고온다

EX) `/api/user/random?count=3`

**request**

- 없음

**response**

```json
{
	"users": [
		{
			"idx": 2,
			"id": "tail"
		},
		{
			"idx": 1,
			"id": "jindo"
		},
		{
			"idx": 3,
			"id": "aa"
		}
	]
}
```

- 성공: 200
- 실패
    - 400: user count를 넘기지 않은 경우

### GET `/api/user/:id/password_question`

사용자의 비밀번호 찾기 질문을 들고온다

EX) `/api/user/jindo12/password_question`

**response**

```json
{
	"passwordQuestion": "고양이 이름"
}
```

- 성공: 200
- 실패
    - 400: 없는 유저인 경우

### POST `/api/user/:id/password_question`

사용자의 비밀번호 찾기 답변이 맞는지 확인

EX) `/api/user/jindo12/password_question`

**request**

```json
{
	"passwordAnswer": "나비"
}
```

**response**

- 성공: 200
    - 비밀번호를 변경할 수 있는 토큰인 `passwordToken` 를 받는다
    - 만료시간: 5분
- 실패
    - 400: 비밀번호 질문과 답변이 일치하지 않는 경우
    - 400: 없는 유저인 경우
    - 404: 토큰이 없는 경우

### PATCH `/api/user/:id`

회원 정보를 변경할 수 있다

EX) `/api/user/jindo`

**request**

닉네임 변경

```jsx
{
  "nickname": "진도?",
	"password": "asdf"
	"themeId": 1,
}
```

- 테마 변경

```json
{
	"themeId": 1
}
```

- 비밀번호 찾기 질문 답변 변경

```json
{
	"passwordQuestion": "우리집 고양이 이름",
	"passwordAnswer": "야옹이"
}
```
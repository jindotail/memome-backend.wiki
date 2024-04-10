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

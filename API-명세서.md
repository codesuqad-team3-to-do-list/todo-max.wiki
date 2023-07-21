### 로그인
| 기능       | HTTP Method | URL                            |
|:---------|:------------|:-------------------------------|
| 로그인                | `POST`   | `/api/login`                         |
| Access Token 재발급   | `POST`   | `/api/auth/reissue-access-token`     |
| 회원 가입             | `POST`   | `/api/signup`                        |

<details>
<summary>로그인</summary>
<div markdown="1">

# FE → BE로 넘길 파라미터

```json
{
  "email": "admin@codesquad.co.kr",
  "password": "1234"
}
```

# BE → FE : 로그인 성공 시

```json
{
	"statusCode": 200,
	"message":{
		"accessToken": "Access Token",
		"refreshToken": "Refresh Token"
	}
}
```

# BE → FE : 로그인 실패 시

```json
{
	"statusCode": 401,
	data": "비밀번호가 일치하지 않거나 없는 회원입니다."
}
```

</div>
</details>

<details>
<summary>Access Token 재발급</summary>
<div markdown="1">

# FE → BE

```json
{
  "refreshToken": "Refresh Token"
}
```

# BE → FE : 재발급 성공 시

```json
{
	"statusCode": 200,
	"message":{
		"accessToken": "Access Token",
		"refreshToken": "Refresh Token"
	}
}
```

# BE → FE : Refresh 토큰 형식 잘못됐을 때

```json
{
	"statusCode": 401,
	"message":{
		"exceptionType": "MALFORMED_JWT_EXCEPTION",
		"message": "잘못된 형식의 토큰입니다."
	}
}
```

# BE → FE : Refresh 토큰 기한 만료됐을 때

```json
{
	"statusCode": 401,
	"message":{
		"exceptionType": "EXPIRED_JWT_EXCEPTION",
		"message": "기한이 만료되었습니다."
	}
}
```

</div>
</details>

<details>
<summary>회원 가입</summary>
<div markdown="1">

# FE → BE

```json
{
	"email": "이메일",
	"password": "비밀번호"
}
```

# BE → FE : 회원가입 성공

```json
{
	"statusCode": 200
}
```

# BE → FE : 회원가입 실패

```json
{
	"statusCode": 400,
	"data": "해당 이메일은 이미 가입된 이메일 입니다. : user06@codesquad.co.kr"
}
```

</div>
</details>


### 카드
| 기능       | HTTP Method | URL                            |
|:---------|:------------|:-------------------------------|
| 컬럼/카드 목록 불러오기 | `POST`  | `/api/columns`                      |
| 카드 등록             | `POST`  | `/api/columns/{columnId}/cards`     |
| 카드 제목/내용 수정    | `POST`  | `/api/cards/{cardId}`               |
| 카드 위치 변경        | `POST`  | `/api/columns/{columnId}/cards/{cardId}` |
| 카드 삭제             | `POST`  | `/api/columns/{columnId}/cards/{cardId}` |

### 히스토리
| 기능       | HTTP Method | URL                            |
|:---------|:------------|:-------------------------------|
| 활동 로그 목록 조회    | `GET`   | `/api/histories?historyId={historyId}&count={count}` |
| 활동 로그 전체 삭제    | `DELETE`| `/api/histories`                     |
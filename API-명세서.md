### 로그인
| 기능       | HTTP Method | URL                            |
|:---------|:------------|:-------------------------------|
| 로그인                | `POST`   | `/api/login`                         |
| Access Token 재발급   | `POST`   | `/api/auth/reissue-access-token`     |
| 회원 가입             | `POST`   | `/api/signup`                        |

### 카드
| 기능       | HTTP Method | URL                            |
|:---------|:------------|:-------------------------------|
| 컬럼/카드 목록 불러오기 | `POST`  | `/api/columns`                      |
| 카드 등록             | `POST`  | `/api/columns/{columnId}/cards`     |
| 카드 제고/내용 수정    | `POST`  | `/api/cards/{cardId}`               |
| 카드 위치 변경        | `POST`  | `/api/columns/{columnId}/cards/{cardId}` |
| 카드 삭제             | `POST`  | `/api/columns/{columnId}/cards/{cardId}` |

### 히스토리
| 기능       | HTTP Method | URL                            |
|:---------|:------------|:-------------------------------|
| 활동 로그 목록 조회    | `GET`   | `/api/histories?historyId={historyId}&count={count}` |
| 활동 로그 전체 삭제    | `DELETE`| `/api/histories`                     |
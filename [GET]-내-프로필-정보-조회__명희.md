## 내 프로필 정보 조회

| 메소드 | 경로                 |
| ------ | -------------------- |
| GET    | /mypage/profile/list |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/87441193-ce963580-c62d-11ea-9f0d-92ec9abb0d9c.png" width = "30%" >

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```



### 응답 바디

| 변수명     | 설명                 | 타입   | 비고 |
| ---------- | -------------------- | ------ | ---- |
| user_name  | user의 이름          |        |      |
| univ_idx   | user의 대학교 인덱스 | Int    |      |
| user_id    | user의 아이디        | String |      |
| user_point | user의 현재 엔진     | Int    |      |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "내 프로필 가져오기 성공",
    "data": {
        "user_name": "부릉이",
        "univ_idx": 1,
        "user_id": "booster",
        "user_point": 4400
    }
}
```

#### 실패 - 유효하지 않은 token일 경우

```json
{
    "status": 400,
    "success": false,
    "message": "유효하지 않은 token 입니다."
}
```

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```

------
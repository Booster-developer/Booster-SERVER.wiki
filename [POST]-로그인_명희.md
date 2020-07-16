## 로그인

| 메소드 | 경로          |
| ------ | ------------- |
| POST   | /users/signin |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/87592718-4d21ce80-c725-11ea-9914-91a9a164d155.png" width = "30%" >

### 요청 값 설명

| key     | 설명            | 타입   | 비고 |
| ------- | --------------- | ------ | ---- |
| user_id | user의 아이디   | String |      |
| user_pw | user의 비밀번호 | String |      |



### 요청 바디

```json
{
    "user_id" : "bureung00",
    "user_pw" : "1234"
}
```



### 응답 바디

| 변수명         | 설명          | 타입   | 비고 |
| -------------- | ------------- | ------ | ---- |
| university_idx | 대학교 인덱스 | Int    |      |
| accessToken    | 유효 토큰     | String |      |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "university_idx": 1,
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkeCI6MiwiaWF0IjoxNTk0OTIxNzk2LCJleHAiOjE1OTg1MjE3OTYsImlzcyI6IkJvb3N0ZXIifQ.G5H3-wzANckU-Qswu8TmwsuMAKGZh_P6fiIEUARzd6o"
    }
}
```

#### 실패 - 없는 ID

```json
{
    "status": 400,
    "success": false,
    "message": "존재하지 않는 회원입니다."
}
```

#### 실패 - 비밀번호 불일치

```json
{
    "status": 400,
    "success": false,
    "message": "비밀번호가 맞지 않습니다."
}
```

#### 실패 - 요청 바디 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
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
## 로그인

| 메소드 | 경로          |
| ------ | ------------- |
| POST   | /users/signin |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/86835453-191c2d00-c0d7-11ea-9625-6752d031b5ea.png" width = "30%" >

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
        "accessToken": "dalkdsjfoivzclkzvjnsadfkjqlijqiuweroiuweqjrlkqewn,mnxcv,ncxzljksdfiwqn"
    }
}
```

#### 실패

```json
{
    "status": 400,
    "success": false,
    "message": "잘못된 아이디 또는 비밀번호 입니다."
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
## 비밀번호 확인

| 메소드 | 경로                  |
| ------ | --------------------- |
| POST   | /mypage/profile/check |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/87597126-392d9b00-c72c-11ea-9093-9b3949bf2e1a.png" width = "40%" >

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```



### 요청 값 설명

| key     | 설명            | 타입   | 비고 |
| ------- | --------------- | ------ | ---- |
| user_pw | user의 비밀번호 | String |      |



### 요청 바디

```json
{
    "user_pw" : "1234"
}
```



### 응답 바디

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "비밀번호가 맞습니다."
}
```

#### 실패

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
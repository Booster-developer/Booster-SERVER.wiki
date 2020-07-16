## 회원가입

| 메소드 | 경로          |
| ------ | ------------- |
| POST   | /users/signup |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/86836789-fdb22180-c0d8-11ea-8988-8627603c8ce5.png" width = "30%" >

### 요청 값 설명

| key             | 설명                 | 타입   | 비고 |
| --------------- | -------------------- | ------ | ---- |
| user_name       | user의 이름          | String |      |
| user_university | user의 대학교 인덱스 | Int    |      |
| user_id         | user의 아이디        | String |      |
| user_pw         | user의 비밀번호      | String |      |



### 요청 바디

```json
{
    "user_name" : "천부릉",
    "user_university" : 1,
    "user_id" : "bureung00",
    "user_pw" : "1234"
}
```



### 응답 바디

#### 성공

```json
{
    "status": 201,
    "success": true,
    "message": "회원가입 성공"
}
```

#### 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "회원가입 실패"
}
```

#### 실패 - 사용 불가 아이디

```json
{
    "status": 400,
    "success": false,
    "message": "이미 사용 중인 ID 입니다."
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
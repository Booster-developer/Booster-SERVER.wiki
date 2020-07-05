## 회원가입

| 메소드 | 경로          |
| ------ | ------------- |
| POST   | /users/signup |



### 요청 값 설명

| key             | 설명            | 타입   | 비고 |
| --------------- | --------------- | ------ | ---- |
| user_name       | user의 이름     | String |      |
| user_university | user의 대학교   | String |      |
| user_id         | user의 아이디   | String |      |
| user_pw         | user의 비밀번호 | String |      |



### 요청 바디

```json
{
    "user_name" : "천부릉",
    "user_university" : "부스터대학교",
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

#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```

------
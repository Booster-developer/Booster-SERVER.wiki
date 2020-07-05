## 아이디 중복 확인

| 메소드 | 경로           |
| ------ | -------------- |
| POST   | /users/idcheck |



### 요청 값 설명

| key     | 설명          | 타입   | 비고 |
| ------- | ------------- | ------ | ---- |
| user_id | user의 아이디 | String |      |



### 요청 바디

```json
{
    "user_id" : "bureung00"
}
```



### 응답 바디

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "사용 가능한 ID 입니다."
}
```

#### 실패

```json
{
    "status": 400,
    "success": false,
    "message": "이미 사용 중인 ID 입니다."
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
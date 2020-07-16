## ID 중복 확인

| 메소드 | 경로           |
| ------ | -------------- |
| POST   | /users/idcheck |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/86835077-94c9aa00-c0d6-11ea-8c4e-fe3975779d2e.png" width = "40%" >
<img src="https://user-images.githubusercontent.com/39720852/86835070-92ffe680-c0d6-11ea-9808-d38b1841aa9e.png" width = "40%" >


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
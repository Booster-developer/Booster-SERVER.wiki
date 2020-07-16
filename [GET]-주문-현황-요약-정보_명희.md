## 주문 현황 요약 정보

| 메소드 | 경로         |
| ------ | ------------ |
| GET    | /home/orders |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/87592786-6460bc00-c725-11ea-83c5-77fc56d8bf4b.png" width = "30%">

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkeCI6MSwiaWF0IjoxNTk0MDI1NzE2LCJleHAiOjE1OTc2MjU3MTYsImlzcyI6IkJvb3N0ZXIifQ.FtWfnt4rlyYH9ZV3TyOjLZXOkeR7ya96afmA0zJqTI8"
```



### 응답 바디

| 변수명     | 설명        | 타입   | 비고                                                       |
| ---------- | ----------- | ------ | ---------------------------------------------------------- |
| home_state | 홈 상태     | Int    | 0:대기하기 상태, 1: 접수, 2:인쇄중, 3:인쇄완료, 4:픽업완료 |
| user_name  | user의 이름 | String |                                                            |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "주문 현황 요약 정보 가져오기 성공",
    "data" : {
        "home_state" : 3,
        "user_name" : "부릉이"
    }
}
```

#### 실패 - 주문 내역이 없는 경우

```json
{
    "status": 403,
    "success": false,
    "message": "주문 내역이 없습니다"
}
```

#### 실패 - 유효하지 않은 token일 경우

```json
{
    "status": 403,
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
## 픽업 완료 처리

| 메소드 | 경로                        |
| ------ | --------------------------- |
| PUT    | /progress/:order_idx/pickup |

### 해당 View
<img src="https://user-images.githubusercontent.com/39720852/87697350-f243b200-c7cc-11ea-9859-5eb9b9b7a4ed.PNG" width = "30%">

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkeCI6MSwiaWF0IjoxNTk0MDI1NzE2LCJleHAiOjE1OTc2MjU3MTYsImlzcyI6IkJvb3N0ZXIifQ.FtWfnt4rlyYH9ZV3TyOjLZXOkeR7ya96afmA0zJqTI8
"
```



### 요청  쿼리

| 변수명    | 설명            | 타입 | 비고 |
| --------- | --------------- | ---- | ---- |
| order_idx | 주문번호 인덱스 | Int  |      |



### 응답 바디

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "픽업 완료 처리 성공"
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

#### 실패 - 잘못된 order_idx일 경우

```json
{
    "status": 403,
    "success": false,
    "message": "잘못된 order_idx 입니다."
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
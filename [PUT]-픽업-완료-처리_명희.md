## 픽업 완료 처리

| 메소드 | 경로                        |
| ------ | --------------------------- |
| PUT    | /progress/:order_idx/pickup |

### 해당 View
<img src="https://user-images.githubusercontent.com/39720852/86839772-d1989f80-c0dc-11ea-9310-d4913eb45c33.png" width = "30%">

### 요청 헤더

```json
token : "ajdsfoqnernmqoeiroicvuzioadslkfjqenwrm"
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
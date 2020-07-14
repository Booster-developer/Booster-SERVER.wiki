## 알림 내역 확인 처리

| 메소드 | 경로                      |
| ------ | ------------------------- |
| PUT    | /mypage/notice/:order_idx |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/87476796-f43d3200-c661-11ea-8872-d732277ff476.png" width = "30%">

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkeCI6MiwiaWF0IjoxNTk0MjQzNDgxLCJleHAiOjE1OTc4NDM0ODEsImlzcyI6IkJvb3N0ZXIifQ.PoBiw8rnQY5SYZLVxQDcO3wnpfyHyM1V7ae-xAVloq0"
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
    "message": "알림 내역 확인 처리 성공"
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
## 알림 내역

| 메소드 | 경로                   |
| ------ | ---------------------- |
| GET    | /mypage/notice/history |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/87476796-f43d3200-c661-11ea-8872-d732277ff476.png" width = "30%">

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkeCI6MiwiaWF0IjoxNTk0MjQzNDgxLCJleHAiOjE1OTc4NDM0ODEsImlzcyI6IkJvb3N0ZXIifQ.PoBiw8rnQY5SYZLVxQDcO3wnpfyHyM1V7ae-xAVloq0"
```



### 응답 바디

| 변수명         | 설명           | 타입    | 비고              |
| -------------- | -------------- | ------- | ----------------- |
| notice_confirm | 알림 확인 여부 | Boolean | 0: 확인, 1:미확인 |
| notice_idx     | 주문 번호      | Int     |                   |
| notice_time    | 알림 일시      | String  |                   |
| store_name     | 매장 이름      | String  |                   |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "알림 내역 조회 성공",
    "data" : [
        {
            "notice_confirm": 1,
            "notice_idx" : 41,
            "notice_time" : "2020.05.28 16:57",
            "store_name": "서버천재 천명희"
        },
        {
            "notice_confirm": 0,
            "notice_idx" : 32,
            "notice_time" : "2020.05.13 14:33",
            "store_name": "사랑해 부스터"
        },
        {
            "notice_confirm": 1,
            "notice_idx" : 17,
            "notice_time" : "2020.05.09 16:29",
            "store_name": "김미정 만세"
        },
    ]
}
```

#### 실패 - 알림 내역 없음

```json
{
    "status": 200,
    "success": true,
    "message": "알림 내역이 없습니다."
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
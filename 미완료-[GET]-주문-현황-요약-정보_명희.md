## 주문 현황 요약 정보

| 메소드 | 경로         |
| ------ | ------------ |
| GET    | /home/orders |



### 요청 헤더

```json
token : "ajdsfoqnernmqoeiroicvuzioadslkfjqenwrm"
```



### 응답 바디

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "주문 현황 요약 정보 조회 성공",
    "data" : {
        "homeState" : "접수",
        "summary" : [
            3,
            0,
            2
        ]
    }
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
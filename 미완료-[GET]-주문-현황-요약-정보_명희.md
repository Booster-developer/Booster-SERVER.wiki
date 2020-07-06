## 주문 현황 요약 정보

| 메소드 | 경로         |
| ------ | ------------ |
| GET    | /home/orders |



### 요청 헤더

```json
token : "ajdsfoqnernmqoeiroicvuzioadslkfjqenwrm"
```



### 응답 바디

| 변수명     | 설명                | 타입     | 비고                                        |
| ---------- | ------------------- | -------- | ------------------------------------------- |
| home_state | 홈 상태             | Int      | 0:대기중, 1: 접수, 2:진행, 3:인쇄중, 4:완료, 5:픽업완료 |
| summary    | 주문 현황 요약 정보 | IntArray | [접수,진행,완료] 순서                       |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "주문 현황 요약 정보 조회 성공",
    "data" : {
        "home_state" : 3,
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
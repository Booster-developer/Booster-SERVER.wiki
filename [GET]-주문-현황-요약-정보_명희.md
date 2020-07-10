## 주문 현황 요약 정보

| 메소드 | 경로         |
| ------ | ------------ |
| GET    | /home/orders |

### 해당 View
<img src="https://user-images.githubusercontent.com/39720852/86837608-1969f780-c0da-11ea-85eb-0a610d6b5869.PNG" width = "30%">

### 요청 헤더

```json
token : "https://github.com/Booster-developer/Booster-SERVER/wiki/%5BGET%5D-%EB%82%98%EC%9D%98-%EC%97%94%EC%A7%84-%EC%82%AC%EC%9A%A9-%EB%82%B4%EC%97%AD_%EB%AA%85%ED%9D%AC"
```



### 응답 바디

| 변수명     | 설명                | 타입     | 비고                                        |
| ---------- | ------------------- | -------- | ------------------------------------------- |
| home_state | 홈 상태             | Int      | 0:대기하기 상태, 1: 접수, 2:인쇄중, 3:인쇄완료, 4:픽업완료 |
| summary    | 주문 현황 요약 정보 | IntArray | [접수,진행,완료] 순서                       |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "주문 현황 요약 정보 가져오기 성공",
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
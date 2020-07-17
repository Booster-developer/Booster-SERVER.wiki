## 엔진 사용 내역

| 메소드 | 경로                   |
| ------ | ---------------------- |
| GET    | /mypage/engine/history |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/87593166-fd8fd280-c725-11ea-8f6c-60fc1f55fcee.png" width = "30%">

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkeCI6MiwiaWF0IjoxNTk0MjQzNDgxLCJleHAiOjE1OTc4NDM0ODEsImlzcyI6IkJvb3N0ZXIifQ.PoBiw8rnQY5SYZLVxQDcO3wnpfyHyM1V7ae-xAVloq0"
```



### 응답 바디

| 변수명       | 설명           | 타입    | 비고 |
| ------------ | -------------- | ------- | ---- |
| engine_point | 현재 내 엔진   | Int     |      |
| engine_list  | 엔진 사용 내역 | engines |      |

- engine_list

  | 변수명         | 설명                | 타입    | 비고                  |
  | -------------- | ------------------- | ------- | --------------------- |
  | engine_sign    | 사용/충전 여부      | Boolean | 0: 사용(-), 1:충전(+) |
  | engine_cost    | 사용/충전 엔진 금액 | Int     |                       |
  | engine_time    | 사용 날짜           | String  |                       |
  | engine_history | 내역                | String  |                       |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "나의 엔진 사용 내역 가져오기 성공",
    "data" : {
        "engine_point" : 800,
        "engine_list" : [
            {
                "engine_sign" : 0,
            	"engine_cost" : 500,
                "engine_time" : "2020.05.28 16:57",
                "engine_store_name" : "복사왕 김제본"
            },
            {
                "engine_sign" : 0,
            	"engine_cost" : 1700,
                "engine_time" : "2020.05.28 16:57",
                "engine_store_name" : "혜성복사"
            },
            {
                "engine_sign" : 1,
            	"engine_cost" : 3000,
                "engine_time" : "2020.05.28 16:57",
                "engine_store_name" : "엔진 충전"
            }
        ]
    }
}
```

#### 실패 - 엔진 내역 없음

```json
{
    "status": 200,
    "success": true,
    "message": "엔진 내역이 없습니다.",
    "data": {
        "engine_point": 5000,
        "engine_list": []
    }
}
```

#### 실패 - 유효하지 않은 token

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
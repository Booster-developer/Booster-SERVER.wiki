## 매장 정보 주문

| 메소드 | 경로   | 
| ------ | ------ | 
| POST   |  /orders/:store_idx | 

## 해당 View
<img src="https://user-images.githubusercontent.com/39720852/87694714-7ac05380-c7c9-11ea-8dda-f6d0f162360e.png" width="30%">
<img src="https://user-images.githubusercontent.com/39720852/87694741-84e25200-c7c9-11ea-9aaf-12bbdcaf668e.png" width = "30%">

### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnbdfvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 요청 쿼리
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| store_idx  | 매장 인덱스 | Int    |      |


### 응답 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| order_idx  | 주문 인덱스 |  Int  |     |

#### 성공 

```json
{
    "status": 200,
    "success": true,
    "message": "매장 주문 등록 성공",
    "data": {
        "order_idx": 10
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
#### 실패

```json
{
    "status": 404,
    "success": false,
    "message": "매장 정보 주문 실패"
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

## 주문 결제 완료

| 메소드 | 경로   | 
| ------ | ------ | 
| PUT   |  /orders/:order_idx/payment   | 

### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnbdfvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 요청 쿼리
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| order_idx  | 주문 인덱스 | Int    |      |

### 요청 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| order_comment | 주문 요청 사항 |  String  |  NULL 가능 |
| order_pickup_time | 주문 픽업 시간 |  String  |  즉시 픽업 일 경우 "즉시"라고 입력 |



#### 성공 

```json
{
    "status": 200,
    "success": true,
    "message": "주문 결제 완료 성공"
}
```


#### 실패

```json
{
    "status": 400,
    "success": false,
    "message": "주문 결제 완료 실패"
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

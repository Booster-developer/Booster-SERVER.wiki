## 매장, 파일 정보 주문

| 메소드 | 경로   | 
| ------ | ------ | 
| POST   |  /orders/:store_idx/file | 

### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnbdfvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 요청 쿼리
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| store_idx  | 매장 인덱스 | Int    |      |

### 요청 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| file  | 파일 |  String  |   form-data  |

#### 성공 

```json
{
    "status": 200,
    "success": true,
    "message": "매장,파일 정보 주문 성공"
}
```


#### 실패

```json
{
    "status": 404,
    "success": false,
    "message": "매장,파일 정보 주문 실패"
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

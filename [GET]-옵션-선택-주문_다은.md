## 옵션 선택 주문

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /orders/:file_idx/price | 

## 해당 View
<img src="https://user-images.githubusercontent.com/46866476/86888099-9a55dd00-c134-11ea-802c-4136f60d6bdb.png" width="30%">

### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnbdfvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 요청 쿼리
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| file_idx  | 파일 인덱스 | Int    |      |

### 요청 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| file_color | 흑백/컬러 |  String  |  흑백/컬러 |
| file_direction | 용지 방향 |  String  |  자동/가로/세로 |
| file_sided_type | 단면/양면 |  String  |  단면/양면(가로넘김)/양면(세로넘김) |
| file_collect | 모아찍기 |  Int  |   |
| file_range_start | 인쇄 범위 시작 |  Int  | 전체 인쇄 일 경우 여기에 기입  |
| file_range_end | 인쇄 범위 끝 |  Int  |  전체 인쇄 일 경우 여기는 0으로 |
| file_copy_number | 부수변경 |  Int  |   |

### 응답 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| file_price | 파일 당 주문 가격 |  Int  |  |

#### 성공 

```json
{
    "status": 200,
    "success": true,
    "message": "옵션 선택에 따른 가격 정보 제공 성공",
    "data": {
        "file_price": 240
    }
}
```


#### 실패

```json
{
    "status": 400,
    "success": false,
    "message": "옵션 선택에 따른 가격 정보 제공 실패"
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

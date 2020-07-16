## 파일 정보 주문

| 메소드 | 경로   | 
| ------ | ------ | 
| POST   |  /orders/:order_idx/file | 

## 해당 View
<img src="https://user-images.githubusercontent.com/46866476/86887868-392e0980-c134-11ea-862f-c446bb887a88.png" width="30%">

'+' 버튼 선택해서 로컬 저장소로 이동 후 파일 선택 했을 때의 경우 ! !


### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnbdfvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 요청 쿼리
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| order_idx  | 매장 인덱스 | Int    |      |

### 요청 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| file  | 파일 |  String  |   form-data  |
| thumbnail  | 이미지 파일 |  String  |   form-data  |

### 응답 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| file_idx  | 파일 인덱스 |  Int  |     |

#### 성공 

```json
{
    "status": 200,
    "success": true,
    "message": "매장, 파일 주문 등록 성공",
    "data": {
        "file_idx": 10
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
    "message": "파일 정보 주문 실패"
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

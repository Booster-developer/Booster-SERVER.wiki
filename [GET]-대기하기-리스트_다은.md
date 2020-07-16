## 대기하기 리스트

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /orders/:order_idx/list  | 

## 해당 View
<img src="https://user-images.githubusercontent.com/39720852/87695032-ef938d80-c7c9-11ea-9f18-5aea1de8dfc2.png" width="30%">

### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnbdfvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 요청 쿼리
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| order_idx  | 주문 인덱스 | Int    |      |

### 응답 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| store_name  | 매장 명 | String    |      |
| store_address | 매장 주소   | String |      |
<배열 file_info>
   | file_idx  | 파일 인덱스 | Int    |      |
   | file_name  | 파일 이름 | String    |      |
   | file_extension  | 파일 확장자 | String    |      |
   | file_path | 파일 주소   | String |      |
|  |    |  |      |
| order_price | 주문 가격   | Int |      |


#### 성공 


```json
{
    "status": 200,
    "success": true,
    "message": "대기하기 리스트 가져오기 성공",
    "data": {
        "store_name": "복사왕 김제본",
        "store_address": "서울시 동작구",
        "file_info": [
            {
                "file_idx": 1,
                "file_name": "test",
                "file_extension" : "png",
                "file_path": "https://dsdfdsfsdf/Booster/1594052825689.png"
            },
            {
                "file_idx": 7,
                "file_name": "splash_img_logo",
                "file_extension" : "png",
                "file_path": "https://dsdfdsfsdf/Booster/1594052825689.png"
            }
        ],
        "order_price": 300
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
    "message": "대기하기 리스트 가져오기 실패"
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

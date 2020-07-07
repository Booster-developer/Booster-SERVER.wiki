## 대기하기 리스트

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /orders/:order_idx/list  | 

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
   | file_path | 파일 주소   | String |      |
|  |    |  |      |
| order_price | 주문 가격   | INt |      |


#### 성공 


```json
{
    "status": 200,
    "success": true,
    "message": "대기하기 리스트 가져오기 성공",
    "data": 
       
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

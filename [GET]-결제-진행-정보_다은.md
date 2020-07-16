## 결제 진행 정보 

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /orders/:order_idx/payment  | 

## 해당 View
<img src="https://user-images.githubusercontent.com/39720852/87695472-8102ff80-c7ca-11ea-9c71-0f1a03238b25.png" width="30%">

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
| store_idx | 주문 번호   | Int |      |
< 배열 file_info>
| file_name  | 파일 이름 | String    |      |
| file_extension  | 파일 확장자 | String    |      |
| file_color |  흑백/컬러 | String |      |
| file_direction | 자동/가로/세로  | String |      |
| file_sided_type | 단면/양면(가로넘김)/양면(세로넘김)   | String |      |
| file_collect | 모아찍기   | Int | '개'는 클라에서 붙여주세요~!     |
| file_range | 페이지 범위   | String |  ex. 4~7, 전체 페이지    |
| file_copy_number | 인쇄 부수   | Int |   '부'는 클라에서 붙여주세요~!   |
| file_price | 파일 결제 금액   | Int |  '원'은 클라에서 붙여주세요~!    |
|  |    |  |      |
| order_price | 총 결제금액   | Int |      |
| user_point | 현재 내 엔진   | Int |      |
| user_remain_point | 결제 후 엔진   | Int |      |


#### 성공 


```json
{
    "status": 200,
    "success": true,
    "message": "결제 진행 정보 가져오기 성공",
    "data": {
        "store_name": "복사왕 김제본",
        "store_idx": 1,
        "fileOption": [
            {
                "file_name": "test",
                "file_extension" :"png",
                "file_color": "흑백",
                "file_direction": "가로",
                "file_sided_type": "앙면(가로넘김)",
                "file_collect": 1,
                "file_copy_number": 3,
                "file_price": 240,
                "file_range": "27~13"
            },
            {
                "file_name": "splash_img_logo",
                "file_extension" :"png",
                "file_color": "컬러",
                "file_direction": "세로",
                "file_sided_type": "단면",
                "file_collect": 1,
                "file_copy_number": 2,
                "file_price": 60,
                "file_range": "전체 페이지"
            }
        ],
        "order_price": 300,
        "user_point": 5000,
        "user_remain_point": 4700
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
    "message": "결제 진행 정보 가져오기 실패"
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

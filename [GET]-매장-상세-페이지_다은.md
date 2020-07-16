## 매장 상세 페이지

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /stores/:store_idx/detail   | 

## 해당 View
<img src = "https://user-images.githubusercontent.com/39720852/87684372-244d1800-c7bd-11ea-9829-3c762d7eeb38.png" width="30%"/>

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
| store_image  | 매장 이미지 | String    |      |
| store_name | 매장 이름   | String |      |
| store_address | 매장 주소   | String |     |
| store_location | 매장 상세 위치   | String |   |
| store_time_weekdays | 매장 평일 운영시간   | String |      |
| store_time_saturday | 매장 토요일 운영시간   | String |      |
| store_time_sunday | 매장 일요일 운영시간   | String |      |
| store_phone_number | 매장 전화 번호   | String |      |
| price_color_double | 컬러 양면 가격   | Int |      |
| price_color_single | 컬러 단면 가격   | Int |      |
| price_gray_double | 흑백 양면 가격   | Int |      |
| price_gray_single | 흑백 단면 가격   | Int |      |
| store_favorite | 매장 즐겨찾기 유무   | Boolean | 0: 일반 매장, 1: 즐겨찾는 매장      |
| univ_line | 대학교 지하철 호선  | Int |      |
| store_x_location | 매장 x좌표   | Double |      |
| store_y_location | 매장 y좌표   | Double |      |
| store_open | 매장 운영 유무  | Int | 0: 미운영, 1: 운영     |


#### 성공 

```json
{
    "status": 200,
    "success": true,
    "message": "매장 상세 페이지 가져오기 성공",
    "data": {
        "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/KakaoTalk_Photo_2020-07-13-04-28-30.png",
        "store_name": "숭실복사",
        "store_address": "서울시 동작구 사당로 42",
        "store_location": "숭실대입구역 4번 출구에서 432m",
        "store_time_weekdays": "08:30~22:00",
        "store_time_saturday": "08:30~22:00",
        "store_time_sunday": "휴무",
        "store_phone_number": "02-825-7023",
        "price_color_double": 250,
        "price_color_single": 300,
        "price_gray_double": 40,
        "price_gray_single": 50,
        "univ_line": 7,
        "store_x_location": 37.494812,
        "store_y_location": 126.959138,
        "store_open": 1,
        "store_favorite": 0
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
    "message": "매장 리스트 가져오기 실패"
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

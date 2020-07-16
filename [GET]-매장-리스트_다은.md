## 매장 리스트

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /stores/:univ_idx/list  | 

## 해당 View
<img src="https://user-images.githubusercontent.com/39720852/87684069-c5879e80-c7bc-11ea-847f-7de1fdb1220d.png" width="30%">

### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnb d fvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 요청 쿼리
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| univer_idx  | 대학교 인덱스 | Int    |      |

### 응답 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| store_idx  | 매장 인덱스 | Int    |      |
| store_name | 매장 이름   | String |      |
| store_image | 매장 이미지   | String |      |
| store_location | 매장 위치   | String |      |
| price_color_double | 컬러 양면 가격   | Int |      |
| price_color_single | 컬러 단면 가격   | Int |      |
| price_gray_double | 흑백 양면 가격   | Int |      |
| price_gray_single | 흑백 단면 가격   | Int |      |
| store_x_location | 매장 x 좌표   | Double |      |
| store_y_location | 매장 y 좌표   | Double |      |
| store_double_sale | 양면 할인   | String |      |
| store_favorite | 매장 즐겨찾기 유무   | Boolean | 0: 일반 매장, 1: 즐겨찾는 매장     |
| store_open | 매장 활성 유무   | Boolean | 0: 비활성(미운영) 매장, 1: 활성(운영) 매장     |


#### 성공 

```json
{
    "status": 200,
    "success": true,
    "message": "매장 리스트 가져오기 성공",
    "data": [
        {
            "store_idx": 4,
            "store_name": "진흥 인쇄랜드",
            "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/%E1%84%89%E1%85%AE%E1%86%BC%E1%84%89%E1%85%B5%E1%86%AF%E1%84%83%E1%85%A2-%E1%84%87%E1%85%A9%E1%86%A8%E1%84%89%E1%85%A1%E1%84%8B%E1%85%AA%E1%86%BC%E1%84%80%E1%85%B5%E1%86%B7%E1%84%8C%E1%85%A6%E1%84%87%E1%85%A9%E1%86%AB.jpg",
            "store_location": "숭실대입구역 4번 출구에서 92m",
            "price_color_double": 200,
            "price_color_single": 200,
            "price_gray_double": 50,
            "price_gray_single": 50,
            "store_x_location": 37.495293,
            "store_y_location": 126.955297,
            "store_double_sale": "",
            "store_favorite": 1,
            "store_open": 0
        },
        {
            "store_idx": 3,
            "store_name": "숭실복사",
            "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/%E1%84%89%E1%85%AE%E1%86%BC%E1%84%89%E1%85%B5%E1%86%AF%E1%84%83%E1%85%A2-%E1%84%87%E1%85%A9%E1%86%A8%E1%84%89%E1%85%A1%E1%84%8B%E1%85%AA%E1%86%BC%E1%84%80%E1%85%B5%E1%86%B7%E1%84%8C%E1%85%A6%E1%84%87%E1%85%A9%E1%86%AB.jpg",
            "store_location": "숭실대입구역 4번 출구에서 432m",
            "price_color_double": 300,
            "price_color_single": 300,
            "price_gray_double": 50,
            "price_gray_single": 50,
            "store_x_location": 37.494812,
            "store_y_location": 126.959138,
            "store_double_sale": "양면 할인",
            "store_favorite": 1,
            "store_open": 0
        },
        {
            "store_idx": 1,
            "store_name": "복사왕 김제본",
            "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/%E1%84%89%E1%85%AE%E1%86%BC%E1%84%89%E1%85%B5%E1%86%AF%E1%84%83%E1%85%A2-%E1%84%87%E1%85%A9%E1%86%A8%E1%84%89%E1%85%A1%E1%84%8B%E1%85%AA%E1%86%BC%E1%84%80%E1%85%B5%E1%86%B7%E1%84%8C%E1%85%A6%E1%84%87%E1%85%A9%E1%86%AB.jpg",
            "store_location": "숭실대입구역 4번 출구에서 369m",
            "price_color_double": 40,
            "price_color_single": 40,
            "price_gray_double": 40,
            "price_gray_single": 40,
            "store_x_location": 37.494916,
            "store_y_location": 126.958349,
            "store_double_sale": "양면 할인",
            "store_favorite": 1,
            "store_open": 0
        },
        {
            "store_idx": 2,
            "store_name": "혜성복사",
            "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/%E1%84%89%E1%85%AE%E1%86%BC%E1%84%89%E1%85%B5%E1%86%AF%E1%84%83%E1%85%A2-%E1%84%87%E1%85%A9%E1%86%A8%E1%84%89%E1%85%A1%E1%84%8B%E1%85%AA%E1%86%BC%E1%84%80%E1%85%B5%E1%86%B7%E1%84%8C%E1%85%A6%E1%84%87%E1%85%A9%E1%86%AB.jpg",
            "store_location": "숭실대입구역 4번 출구에서 328m",
            "price_color_double": 50,
            "price_color_single": 50,
            "price_gray_double": 50,
            "price_gray_single": 50,
            "store_x_location": 37.49497,
            "store_y_location": 126.957842,
            "store_double_sale": "양면 할인",
            "store_favorite": 1,
            "store_open": 0
        },
        {
            "store_idx": 5,
            "store_name": "현대문화사",
            "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/%E1%84%89%E1%85%AE%E1%86%BC%E1%84%89%E1%85%B5%E1%86%AF%E1%84%83%E1%85%A2-%E1%84%87%E1%85%A9%E1%86%A8%E1%84%89%E1%85%A1%E1%84%8B%E1%85%AA%E1%86%BC%E1%84%80%E1%85%B5%E1%86%B7%E1%84%8C%E1%85%A6%E1%84%87%E1%85%A9%E1%86%AB.jpg",
            "store_location": "숭실대입구역 4번 출구에서 190m",
            "price_color_double": 200,
            "price_color_single": 200,
            "price_gray_double": 100,
            "price_gray_single": 100,
            "store_x_location": 37.495198,
            "store_y_location": 126.956396,
            "store_double_sale": "",
            "store_favorite": 0,
            "store_open": 0
        },
        {
            "store_idx": 6,
            "store_name": "더숲",
            "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/%E1%84%89%E1%85%AE%E1%86%BC%E1%84%89%E1%85%B5%E1%86%AF%E1%84%83%E1%85%A2-%E1%84%87%E1%85%A9%E1%86%A8%E1%84%89%E1%85%A1%E1%84%8B%E1%85%AA%E1%86%BC%E1%84%80%E1%85%B5%E1%86%B7%E1%84%8C%E1%85%A6%E1%84%87%E1%85%A9%E1%86%AB.jpg",
            "store_location": "숭실대입구역 4번 출구에서 200m",
            "price_color_double": 300,
            "price_color_single": 300,
            "price_gray_double": 50,
            "price_gray_single": 50,
            "store_x_location": 37.49602,
            "store_y_location": 126.958125,
            "store_double_sale": "양면 할인",
            "store_favorite": 0,
            "store_open": 0
        }
    ]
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

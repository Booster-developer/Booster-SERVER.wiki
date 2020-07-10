## 매장 리스트

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /stores/:univ_idx/list  | 

## 해당 View
<img src="https://user-images.githubusercontent.com/46866476/86886862-9de86480-c132-11ea-9463-feadd4a6fff0.png" width="30%">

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
| store_favorite | 매장 즐겨찾기 유무   | Boolean | 0: 일반 매장, 1: 즐겨찾는 매장     |
| store_open | 매장 활성 유무   | Boolean | 0: 비활성(미운영) 매장, 1: 활성(운영) 매장     |

배열 4개 순서 => openFavoriteStore(운영 즐겨찾기 매장), openStore(운영 일반 매장), closeFavoriteStore(미운영 즐겨찾기 매장), closeStore(미운영 일반 매장)

#### 성공 

```json
{
    "status": 200,
    "success": true,
    "message": "매장 리스트 가져오기 성공",
    "data": {
        "openFavoriteStore": [
            {
                "store_idx": 4,
                "store_name": "제본왕 김제본",
                "store_time_weekdays": "08:00-22:00",
                "store_time_saturday": "04:00-20:00",
                "store_time_sunday": "08:00~20:00",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_location": "7번출구 200m",
                "price_color_double": 50,
                "price_color_single": 30,
                "price_gray_double": 40,
                "price_gray_single": 50,
                "store_favorite": 1,
                "store_open": 1
            }
        ],
        "openStore": [
            {
                "store_idx": 6,
                "store_name": "제본왕 김제본",
                "store_time_weekdays": "08:00-22:00",
                "store_time_saturday": "04:00-20:00",
                "store_time_sunday": "08:00~20:00",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_location": "7번출구 200m",
                "price_color_double": 50,
                "price_color_single": 30,
                "price_gray_double": 40,
                "price_gray_single": 50,
                "store_favorite": 0,
                "store_open": 1
            }
        ],
        "closeFavoriteStore": [
            {
                "store_idx": 1,
                "store_name": "복사왕 김제본",
                "store_time_weekdays": "08:00-22:00",
                "store_time_saturday": "휴무",
                "store_time_sunday": "08:00~20:00",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_location": "7번출구 200m",
                "price_color_double": 50,
                "price_color_single": 30,
                "price_gray_double": 40,
                "price_gray_single": 50,
                "store_favorite": 1,
                "store_open": 0
            }
        ],
        "closeStore": [
            {
                "store_idx": 5,
                "store_name": "제본왕 김제본",
                "store_time_weekdays": "08:00-22:00",
                "store_time_saturday": "휴무",
                "store_time_sunday": "08:00~20:00",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_location": "7번출구 200m",
                "price_color_double": 50,
                "price_color_single": 30,
                "price_gray_double": 40,
                "price_gray_single": 50,
                "store_favorite": 0,
                "store_open": 0
            }
        ]
    }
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

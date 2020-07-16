## 주문 탭 매장 선택 리스트 - 최근 매장, (즐겨찾는 매장, 일반 매장) -> 유저 대학 기준

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /stores/list   | 

## 해당 View
<img src="https://user-images.githubusercontent.com/39720852/87696634-0cc95b80-c7cc-11ea-9833-4f5c5601ce40.png" width="30%">

### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnbdfvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 응답 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
< 최근 주문 매장 >
| store_idx  | 매장 인덱스 | Int    |      |
| store_name  | 매장명 |  String   |      |
| store_image  | 매장 사진 |  String   |      |
| store_address  | 매장 주소 |  String   |      |
< 즐겨찾는 매장(배열) - 유저 대학 기준 >
| store_idx  | 매장 인덱스 | Int    |      |
| store_name  | 매장명 |  String   |      |
| store_image  | 매장 사진 |  String   |      |
| store_address  | 매장 주소 |  String   |      |
< 매장 모두 보기(배열) - 유저 대학 기준 >
| store_idx  | 매장 인덱스 | Int    |      |
| store_name  | 매장명 |  String   |      |
| store_image  | 매장 사진 |  String   |      |
| store_address  | 매장 주소 |  String   |      |



#### 성공 

```json
{
    "status": 200,
    "success": true,
    "message": "주문 탭 매장 선택 리스트 성공",
    "data": {
        "recent_order_store": {
            "store_idx": 1,
            "store_name": "복사왕 김제본",
            "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
            "store_address": "서울시 동작구"
        },
        "favorite_store": [
            {
                "store_idx": 1,
                "store_name": "복사왕 김제본",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울시 동작구"
            },
            {
                "store_idx": 4,
                "store_name": "제본왕 김제본",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울시 동작구"
            }
        ],
        "store_all": [
            {
                "store_idx": 1,
                "store_name": "복사왕 김제본",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울시 동작구"
            },
            {
                "store_idx": 4,
                "store_name": "제본왕 김제본",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울시 동작구"
            },
            {
                "store_idx": 5,
                "store_name": "제본왕 김제본",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울시 동작구"
            }
        ]
    }
}
```


#### 성공 - 최근, 즐겨찾기 매장 없을 때
```json
{
    "status": 200,
    "success": true,
    "message": "주문 탭 매장 선택 리스트 성공",
    "data": {
        "store_all": [
            {
                "store_idx": 1,
                "store_name": "복사왕 김제본",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울 동작구 사당로 36"
            },
            {
                "store_idx": 2,
                "store_name": "혜성복사",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울 동작구 사당로 32"
            },
            {
                "store_idx": 3,
                "store_name": "숭실복사",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울 동작구 사당로 42"
            },
            {
                "store_idx": 4,
                "store_name": "진흥 인쇄랜드",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울 동작구 사당로 8"
            },
            {
                "store_idx": 5,
                "store_name": "현대문화사",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울 동작구 사당로 18-1"
            },
            {
                "store_idx": 6,
                "store_name": "더숲",
                "store_image": "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/1594054927002.png",
                "store_address": "서울 동작구 상도로 369"
            }
        ]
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
    "message": "주문 탭 매장 선택 리스트 실패"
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

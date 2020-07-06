## 주문 현황 리스트

| 메소드 | 경로           |
| ------ | -------------- |
| GET    | /progress/list |



### 요청 헤더

```json
token : "ajdsfoqnernmqoeiroicvuzioadslkfjqenwrm"
```



### 응답 바디

| 변수명        | 설명             | 타입   | 비고 |
| ------------- | ---------------- | ------ | ---- |
| booster_count | 가동 부스터 개수 | Int    |      |
| order_list    | 주문 현황 리스트 | orders | 배열 |

- order_list

  | 변수명           | 설명           | 타입   | 비고                                                    |
  | ---------------- | -------------- | ------ | ------------------------------------------------------- |
  | order_idx        | 주문번호       | Int    |                                                         |
  | order_store_name | 매장명         | String |                                                         |
  | order_time       | 주문 일시      | String |                                                         |
  | order_title      | 주문 내역      | String |                                                         |
  | order_state      | 주문 처리 상태 | Int    | 0:대기중, 1: 접수, 2:진행, 3:인쇄중, 4:완료, 5:픽업완료 |



#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "주문 현황 리스트 조회 성공",
    "data" : {
        "booster_count" : 3,
        "order_list" : [
            {
                "order_idx" : 121,
                "order_store_name" : "복사왕 김제본",
                "order_time" : "2020.07.18 07:32",
                "order_title" : "데이터 분석.pdf 외 2건",
                "order_state" : 1
            },
            {
                "order_idx" : 120,
                "order_store_name" : "혜성복사",
                "order_time" : "2020.07.17 18:58",
                "order_title" : "기획경선포폴(최수종).pdf",
                "order_state" : 3
            },
            {
                "order_idx" : 119,
                "order_store_name" : "숭실복사",
                "order_time" : "2020.07.16 07:09",
                "order_title" : "부스터사랑해.pdf 외 2건",
                "order_state" : 4
            }
    	]
    }
}
```

#### 실패 - 유효하지 않은 token일 경우

```json
{
    "status": 403,
    "success": false,
    "message": "유효하지 않은 token 입니다."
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

------
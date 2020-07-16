## 주문 현황 상세 리스트

| 메소드 | 경로                      |
| ------ | ------------------------- |
| GET    | /progress/:order_idx/list |

### 해당 View

<img src="https://user-images.githubusercontent.com/39720852/87592940-a38f0d00-c725-11ea-904f-8cde6b4a6ad9.png" width = "30%">

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkeCI6MSwiaWF0IjoxNTk0MDI1NzE2LCJleHAiOjE1OTc2MjU3MTYsImlzcyI6IkJvb3N0ZXIifQ.FtWfnt4rlyYH9ZV3TyOjLZXOkeR7ya96afmA0zJqTI8"
```



### 요청 쿼리

| key       | 설명            | 타입 | 비고 |
| --------- | --------------- | ---- | ---- |
| order_idx | 주문번호 인덱스 | Int  |      |



### 응답 바디

| 변수명           | 설명             | 타입   | 비고                                                         |
| ---------------- | ---------------- | ------ | ------------------------------------------------------------ |
| order_idx        | 주문 번호        | Int    |                                                              |
| order_store_name | 주문 매장명      | String |                                                              |
| order_state      | 주문 상태        | Int    | 0:대기하기 상태, 1: 접수, 2:인쇄중, 3:인쇄완료, 4:픽업완료 중 **1~3 상태만 표시** |
| order_time       | 주문 일시        | String |                                                              |
| order_price      | 총 결제 금액     | Int    |                                                              |
| order_comment    | 주문 요청 사항   | String |                                                              |
| order_file_list  | 주문 파일 리스트 | files  | 배열                                                         |

- order_file_list

  | 변수명              | 설명         | 타입   | 비고 |
  | ------------------- | ------------ | ------ | ---- |
  | file_thumbnail_path | 썸네일 경로  | String |      |
  | file_name           | 파일명       | String |      |
  | file_extension      | 파일 확장자  | String |      |
  | file_price          | 파일 가격    | Int    |      |
  | file_color          | 컬러 여부    | String |      |
  | file_range_start    | 범위(시작)   | Int    |      |
  | file_range_end      | 범위(끝)     | Int    |      |
  | file_sided_type     | 양/단면 여부 | String |      |
  | file_direction      | 용지 방향    | String |      |
  | file_collect        | 모아찍기     | Int    |      |
  | file_copy_number    | 부수         | Int    |      |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "주문 현황 상세 리스트 가져오기 성공",
    "data" : {
        "order_idx" : 62,
        "order_store_name" : "복사왕 김제본",
     	"order_state" : 2,
        "order_time" : "2020.07.18 07:32",
        "order_price" : 2100,
        "order_comment" : "소장님 사진 찍어주세요",
        "order_file_list" : [
        	{
                "file_thumbnail_path" : "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/KakaoTalk_Photo_2020-07-13-04-23-01.png",
                "file_name" : "베버 소장 분석 강의노트",
                "file_extension" : "PDF",
                "file_price" : 250,
            	"file_color" : "컬러",
                "file_range_start" : 0,
                "file_range_end" : 0,
                "file_sided_type" : "양면-가로넘김",
                "file_direction" : "가로",
                "file_collect" : 1,
                "file_copy_number" : 1
            },
            {
                "file_thumbnail_path" : "https://danibucket0731.s3.ap-northeast-2.amazonaws.com/Booster/KakaoTalk_Photo_2020-07-13-04-23-01.png",
                "file_name" : "부스터 최고야",
                "file_extension" : "png",
                "file_price" : 320,
            	"file_color" : "흑백",
                "file_range_start" : 3,
                "file_range_end" : 4,
                "file_sided_type" : "단면",
                "file_direction" : "세로",
                "file_collect" : 2,
                "file_copy_number" : 2
            }
        ]    
    }
}
```

#### 실패 - 주문 내역이 없는 경우

```json
{
    "status": 403,
    "success": false,
    "message": "주문 내역이 없습니다"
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
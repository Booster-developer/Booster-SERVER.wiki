## 알림 내역

| 메소드 | 경로           |
| ------ | -------------- |
| GET    | /mypage/notice |



### 요청 헤더

```json
token : "ajdsfoqnernmqoeiroicvuzioadslkfjqenwrm"
```



### 응답 바디

| 변수명        | 설명      | 타입   | 비고 |
| ------------- | --------- | ------ | ---- |
| notice_number | 주문 번호 | Int    |      |
| notice_time   | 주문 일시 | String |      |

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "알림 내역 조회 성공",
    "data" : [
        {
        	"notice_number" : 41,
        	"notice_time" : "2020.05.28 16:57" 
        },
        {
        	"notice_number" : 32,
        	"notice_time" : "2020.05.13 14:33" 
        },
        {
         	"notice_number" : 17,
        	"notice_time" : "2020.05.09 16:29" 
        },
    ]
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
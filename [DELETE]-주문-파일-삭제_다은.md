## 주문 파일 삭제

| 메소드 | 경로               |
| ------ | ------------------ |
| DELETE | /orders/:file_idx |

## 해당 View
<img src="https://user-images.githubusercontent.com/39720852/87696501-d7bd0900-c7cb-11ea-87b6-ba68103343a6.PNG" width="30%">
<img src="https://user-images.githubusercontent.com/39720852/87696533-e5728e80-c7cb-11ea-848e-47bb4e73c87e.png" width="30%">

### 요청 헤더

```json
token : "ajdsfoqnernmqoeiroicvuzioadslkfjqenwrm"
```



### 요청  쿼리

| 변수명    | 설명 | 타입 | 비고 |
| --------- | ---- | ---- | ---- |
| file_idx | 파일 인덱스  |Int     |      |



### 응답 바디

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "주문 파일 삭제 성공"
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

#### 실패 - 잘못된 file_idx일 경우

```json
{
    "status": 403,
    "success": false,
    "message": "잘못된 file_idx 입니다."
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


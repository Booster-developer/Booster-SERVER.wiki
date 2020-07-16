## 팝업 옵션 정보

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /orders/:file_idx/options  | 

## 해당 View
<img src="https://user-images.githubusercontent.com/39720852/87695100-0cc85c00-c7ca-11ea-9e2b-e23d0c3bbdd7.png" width="30%">

### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnbdfvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 요청 쿼리
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| file_idx  | 파일 인덱스 | Int    |      |

### 응답 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| file_color |  흑백/컬러 | String |      |
| file_direction | 자동/가로/세로  | String |      |
| file_sided_type | 단면/양면(가로넘김)/양면(세로넘김)   | String |      |
| file_collect | 모아찍기   | Int | '개'는 클라에서 붙여주세요~!     |
| file_range | 페이지 범위   | String |  ex. 4~7, 전체 페이지    |
| file_copy_number | 인쇄 부수   | Int |   '부'는 클라에서 붙여주세요~!   |



#### 성공 


```json
{
    "status": 200,
    "success": true,
    "message": "결제 진행 정보 가져오기 성공",
    "data": {
        "file_color": "흑백",
        "file_direction": "가로",
        "file_sided_type": "앙면(가로넘김)",
        "file_collect": 1,
        "file_copy_number": 3,
        "file_range": "13~27"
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
    "message": "팝업 옵션 정보 가져오기 실패"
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

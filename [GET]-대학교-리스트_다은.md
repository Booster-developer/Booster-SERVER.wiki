## 대학교 리스트

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /stores/university  | 

## 해당 View
<img src="https://user-images.githubusercontent.com/46866476/86886851-9a54dd80-c132-11ea-8c9e-db49cbf3f38f.png" width="30%">

### 응답 바디
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| univ_idx  | 대학 인덱스 | Int    |      |
| univ_name | 대학 이름   | String |      |
| univ_address  | 대학 주소 | String    |      |
| univ_line | 대학 지하철 호선   | Int |      |

#### 성공 


```json
{
    "status": 200,
    "success": true,
    "message": "대학교 리스트 가져오기 성공",
    "data": [
        {
            "univ_idx": 1,
            "univ_name": "숭실대학교",
            "univ_address": "서울시 동작구 어딘가",
            "univ_line": 7
        },
        {
            "univ_idx": 2,
            "univ_name": "중앙대학교",
            "univ_address": "서울시 동작구 어딘가",
            "univ_line": 9
        },
        {
            "univ_idx": 3,
            "univ_name": "서울대학교",
            "univ_address": "서울시 관악구 어딘가",
            "univ_line": 2
        }
    ]
}
```
#### 실패

```json
{
    "status": 404,
    "success": false,
    "message": "대학교 리스트 가져오기 실패"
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

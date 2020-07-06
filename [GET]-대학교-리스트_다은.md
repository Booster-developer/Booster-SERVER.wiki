## 대학교 리스트

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /stores/university  | 


### 응답 바디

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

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
    "data": {
        숭실대학교,
        서울대학교,
        중앙대학교
    }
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

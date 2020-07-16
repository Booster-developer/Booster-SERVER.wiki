## 즐겨찾기 등록 및 해지

| 메소드 | 경로   | 
| ------ | ------ | 
| PUT   |  /stores/:store_idx/favorite  | 

## 해당 View
<img src="https://user-images.githubusercontent.com/39720852/87685027-e3093800-c7bd-11ea-987a-af6125c6d8f9.PNG" width="30%">

### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnb d fvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 요청 쿼리
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| store_idx  | 매장 인덱스 | Int    |      |



#### 즐겨찾기 등록 -성공
```json
{
    "status": 201,
    "success": true,
    "message": "매장 즐겨찾기 등록 성공"
}
```

#### 즐겨찾기 해지 -성공
```json
{
    "status": 200,
    "success": true,
    "message": "매장 즐겨찾기 해지 성공"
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

## 즐겨찾기 등록

| 메소드 | 경로   | 
| ------ | ------ | 
| POST   |  /stores/:store_idx/favorite  | 

## 해당 View
<img src="https://user-images.githubusercontent.com/46866476/86887382-6af2a080-c133-11ea-9f34-7529641079b5.png" width="30%">

### 요청 헤더
```json
"token" : "dhvksjndfljeoaifjhiewhdoiqwejfoijiu2367teuirgnlkdcmvlmnb d fvwru20i3epdfnjxmcvlksnbgfhsoifjvdsjv"
```

### 요청 쿼리
| 변수명          | 설명        | 타입   | 비고 |
| ------------- | ----------- | ------ | ---- |
| store_idx  | 매장 인덱스 | Int    |      |



#### 성공 

```json
{
    "status": 200,
    "success": true,
    "message": "매장 즐겨찾기 등록 성공"
}
```


#### 이미 등록된 매장일 때 - 실패

```json
{
    "status": 400,
    "success": false,
    "message": "이미 즐겨찾기 등록된 매장입니다."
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

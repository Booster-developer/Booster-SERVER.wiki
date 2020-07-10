## 프로필 수정

| 메소드 | 경로            |
| ------ | --------------- |
| PUT    | /mypage/profile |

### 해당 View
<img src="https://user-images.githubusercontent.com/39720852/86840106-4a97f700-c0dd-11ea-8dfb-3c3dc3af7e79.PNG" width = "30%">

### 요청 헤더

```json
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkeCI6MiwiaWF0IjoxNTk0MjQzNDgxLCJleHAiOjE1OTc4NDM0ODEsImlzcyI6IkJvb3N0ZXIifQ.PoBiw8rnQY5SYZLVxQDcO3wnpfyHyM1V7ae-xAVloq0"
```



### 요청 값 설명

| key             | 설명            | 타입   | 비고 |
| --------------- | --------------- | ------ | ---- |
| user_name       | 변경할 이름     | String |      |
| user_university | user의 대학교 인덱스	 | Int |      |
| user_pw         | 변경할 비밀번호 | String |      |



### 요청 바디

```json
{
    "user_name" : "천부와아아아아앙",
    "user_university" : 2,
    "user_pw" : "abcd"
}
```



### 응답 바디

#### 성공

```json
{
    "status": 200,
    "success": true,
    "message": "프로필 수정 성공",
    "data" : {
        "user_name" : "천부와아아아아앙",
        "user_university" : 2,
        "user_pw" : "abcd"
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
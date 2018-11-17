
## 오늘의 감정 상태 읽어오기

| 메소드 | 경로              | 짧은 설명                 |
| ------ | ----------------- | ------------------------- |
| GET    | /today/{오늘날짜} | 오늘의 감정 상태 읽어오기 |

### 요청

### ("오늘날짜" 데이터타입은 String)

```
api/today/2018-11-15
```

### 요청 헤더

```
authorization : token
```

#### 조회 성공

### 응답 바디

#### 세부사항 가져오기 성공

```json
{
    "message": "success",
    "data": [
        {
            "good": 5,
            "bad": null,
            "comment": "기분 열라열라열라열라 좋음"
        }
    ]
}
```

#### 해당 날짜에 감정이 존재하지 않을 때

```json
{
    "message": "get today's feeling fail"
}
```

#### 유효하지 않는 token일 때 

```json
{
    "message": "access denied"
}
```
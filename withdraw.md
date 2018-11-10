# 인출하기
## 해당 사용자의 가상계좌 저금리스트를 삭제하기

| 메소드 | 경로    | 짧은 설명                               |
| ------ | ------- | --------------------------------------- |
| DELETE | /saving | 사용자가 저금한 모든 리스트 데이터 삭제 |

### 요청 헤더

```
Content-Type: application/json
authorization : token
```

### 응답 바디

#### 삭제 성공

```json
{
    message : "success"
}
```

#### 삭제 실패

```json
{
    message: 'database failure'
}
```

#### 유효하지 않은 token일때 

```json
{
    message: 'database failure'
}
```


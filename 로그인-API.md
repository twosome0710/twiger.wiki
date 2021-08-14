## Request

- URI: /users/token
- HTTP method: POST
- request body

```
{
    email: STRING,
    password: STRING
}
```

## Response

### 1. 성공

- HTTP Status Code: 201(Created)
- response body

```
{
    token: STRING
}
```

### 2. 실패 - 잘못된 이메일, 비밀번호, 양식 확인

- HTTP Status Code: 400
- response body

```
{
    message: STRING
}
```

### 3. 실패 - 기타

- HTTP Status Code: 500
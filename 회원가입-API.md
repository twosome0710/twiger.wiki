## Request

- URI: /users
- HTTP method: POST
- request body

    ```
    {
        email: STRING,
        passowrd: STRING,
        name: STRING,
        birth: DATE // 0000-00-00
    }
    ```

## Response

### 1. success

    - HTTP Status Code: 201(Created)
    - response body

    ```
    {
        pid: STRING,
        message: STRING
    }
    ```

### 2. 실패 - 잘못된 양식 또는 이메일 중복

    - HTTP Status Code: 400(Bad Request)
    - response body

    ```
    {
        message: STRING
    }
    ```

### 3. 실패 - 기타

    - HTTP Status Code: 500 (Internal Sever Error)
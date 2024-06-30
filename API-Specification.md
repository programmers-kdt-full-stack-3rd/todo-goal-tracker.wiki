# `API Specification`

1. **회원가입 및 로그인**
    - **POST /api/register**
        - 설명: 새로운 사용자 계정 생성
        - 요청 바디: `{ "username": "string", "password": "string" }`
        - 응답: `{ "id": "number", "username": "string", "token": "string" }`
    - **POST /api/login**
        - 설명: 사용자 로그인
        - 요청 바디: `{ "username": "string", "password": "string" }`
        - 응답: `{ "id": "number", "username": "string", "token": "string" }`

2. **목표 카테고리**
    - **POST /api/categories**
        - 설명: 새로운 목표 카테고리 생성
        - 요청 바디: `{ "name": "string" }`
        - 응답: `{ "id": "number", "name": "string" }`
    - **GET /api/categories**
        - 설명: 모든 목표 카테고리 조회
        - 응답: `[ { "id": "number", "name": "string" } ]`
    - **PUT /api/categories/:id**
        - 설명: 목표 카테고리 수정
        - 요청 바디: `{ "name": "string" }`
        - 응답: `{ "id": "number", "name": "string" }`
    - **DELETE /api/categories/:id**
        - 설명: 목표 카테고리 삭제
        - 응답: `{ "message": "Category deleted successfully" }`

3. **To-Do 리스트**
    - **POST /api/categories/:categoryId/todo**
        - 설명: 새로운 To-Do 항목 생성
        - 요청 바디: `{ "title": "string", "description": "string" }`
        - 응답: `{ "id": "number", "title": "string", "description": "string", "completed": "boolean" }`
    - **GET /api/categories/:categoryId/todo**
        - 설명: 특정 목표 카테고리 내 모든 To-Do 항목 조회
        - 응답: `[ { "id": "number", "title": "string", "description": "string", "completed": "boolean" } ]`
    - **PUT /api/todo/:id**
        - 설명: 특정 To-Do 항목 수정
        - 요청 바디: `{ "title": "string", "description": "string" }`
        - 응답: `{ "id": "number", "title": "string", "description": "string", "completed": "boolean" }`
    - **DELETE /api/todo/:id**
        - 설명: 특정 To-Do 항목 삭제
        - 응답: `{ "message": "To-Do deleted successfully" }`

4. **To-Do 체크(달성)**
    - **PUT /api/todo/:id/completion**
        - 설명: 특정 To-Do 항목 완료 상태로 변경
        - 요청 바디: `{ "completed": "boolean" }`
        - 응답: `{ "id": "number", "title": "string", "description": "string", "completed": "boolean" }`

5. **통계**
    - **GET /api/categories/:categoryId/statistics**
        - 설명: 특정 목표 카테고리의 To-Do 달성률 조회
        - 응답: `{ "total": "number", "completed": "number", "completionRate": "number" }`


# `상세 Spec`

## 1. 회원가입 및 로그인

### POST /api/register

**설명**

- 새로운 사용자 계정 생성

**Request body**

```json
{
  "username": "string",
  "password": "string"
}
```

| field    | type   | required | description      |
| -------- | ------ | -------- | ---------------- |
| username | String | true     | 사용자 이름      |
| password | String | true     | 사용자 비밀번호  |

**Response body**

```json
{
  "id": 1,
  "username": "string",
  "token": "string"
}
```

| field    | type   | required | description    |
| -------- | ------ | -------- | -------------- |
| id       | Number | true     | 사용자 ID      |
| username | String | true     | 사용자 이름    |
| token    | String | true     | 인증 토큰      |

---

### POST /api/login

**설명**

- 사용자 로그인

**Request body**

```json
{
  "username": "string",
  "password": "string"
}
```

| field    | type   | required | description      |
| -------- | ------ | -------- | ---------------- |
| username | String | true     | 사용자 이름      |
| password | String | true     | 사용자 비밀번호  |

**Response body**

```json
{
  "id": 1,
  "username": "string",
  "token": "string"
}
```

| field    | type   | required | description    |
| -------- | ------ | -------- | -------------- |
| id       | Number | true     | 사용자 ID      |
| username | String | true     | 사용자 이름    |
| token    | String | true     | 인증 토큰      |

---

## 2. 목표 카테고리

### POST /api/categories

**설명**

- 새로운 목표 카테고리 생성

**Request body**

```json
{
  "name": "string"
}
```

| field | type   | required | description  |
| ----- | ------ | -------- | ------------ |
| name  | String | true     | 카테고리 이름 |

**Response body**

```json
{
  "id": 1,
  "name": "string"
}
```

| field | type   | required | description  |
| ----- | ------ | -------- | ------------ |
| id    | Number | true     | 카테고리 ID  |
| name  | String | true     | 카테고리 이름 |

---

### GET /api/categories

**설명**

- 모든 목표 카테고리 조회

**Response body**

```json
[
  {
    "id": 1,
    "name": "string"
  }
]
```

| field | type   | required | description  |
| ----- | ------ | -------- | ------------ |
| id    | Number | true     | 카테고리 ID  |
| name  | String | true     | 카테고리 이름 |

---

### PUT /api/categories/:id

**설명**

- 목표 카테고리 수정

**Request body**

```json
{
  "name": "string"
}
```

| field | type   | required | description  |
| ----- | ------ | -------- | ------------ |
| name  | String | true     | 카테고리 이름 |

**Response body**

```json
{
  "id": 1,
  "name": "string"
}
```

| field | type   | required | description  |
| ----- | ------ | -------- | ------------ |
| id    | Number | true     | 카테고리 ID  |
| name  | String | true     | 카테고리 이름 |

---

### DELETE /api/categories/:id

**설명**

- 목표 카테고리 삭제

**Response body**

```json
{
  "message": "Category deleted successfully"
}
```

| field   | type   | required | description          |
| ------- | ------ | -------- | -------------------- |
| message | String | true     | 삭제 성공 메시지     |

---

## 3. To-Do 리스트

### POST /api/categories/:categoryId/todo

**설명**

- 새로운 To-Do 항목 생성

**Request body**

```json
{
  "title": "string",
  "description": "string"
}
```

| field       | type   | required | description   |
| ----------- | ------ | -------- | ------------- |
| title       | String | true     | To-Do 제목    |
| description | String | false    | To-Do 설명    |

**Response body**

```json
{
  "id": 1,
  "title": "string",
  "description": "string",
  "completed": false
}
```

| field       | type    | required | description   |
| ----------- | ------- | -------- | ------------- |
| id          | Number  | true     | To-Do ID      |
| title       | String  | true     | To-Do 제목    |
| description | String  | false    | To-Do 설명    |
| completed   | Boolean | true     | 완료 여부     |

---

### GET /api/categories/:categoryId/todo

**설명**

- 특정 목표 카테고리 내 모든 To-Do 항목 조회

**Response body**

```json
[
  {
    "id": 1,
    "title": "string",
    "description": "string",
    "completed": false
  }
]
```

| field       | type    | required | description   |
| ----------- | ------- | -------- | ------------- |
| id          | Number  | true     | To-Do ID      |
| title       | String  | true     | To-Do 제목    |
| description | String  | false    | To-Do 설명    |
| completed   | Boolean | true     | 완료 여부     |

---

### PUT /api/todo/:id

**설명**

- 특정 To-Do 항목 수정

**Request body**

```json
{
  "title": "string",
  "description": "string"
}
```

| field       | type   | required | description   |
| ----------- | ------ | -------- | ------------- |
| title       | String | true     | To-Do 제목    |
| description | String | false    | To-Do 설명    |

**Response body**

```json
{
  "id": 1,
  "title": "string",
  "description": "string",
  "completed": false
}
```

| field       | type    | required | description   |
| ----------- | ------- | -------- | ------------- |
| id          | Number  | true     | To-Do ID      |
| title       | String  | true     | To-Do 제목    |
| description | String  | false    | To-Do 설명    |
| completed   | Boolean | true     | 완료 여부     |

---

### DELETE /api/todo/:id

**설명**

- 특정 To-Do 항목 삭제

**Response body**

```json
{
  "message": "To-Do deleted successfully"
}
```

| field   | type   | required | description      |
| ------- | ------ | -------- | ---------------- |
| message | String | true     | 삭제 성공 메시지 |

---

## 4. To-Do 체크(달성)

### PUT /api/todo/:id/completion

**설명**

- 특정 To-Do 항목 완료 상태로 변경

**Request body**

```json
{
  "completed": "boolean"
}
```

| field     | type    | required | description   |
| --------- | ------- | -------- | ------------- |
| completed | Boolean | true     | 완료 여부     |

**Response body**

```json
{
  "id": 1,
  "title": "string",
  "description": "string",
  "completed": false
}
```

| field       | type    | required | description   |
| ----------- | ------- | -------- | ------------- |
| id          | Number  | true     | To-Do ID      |
| title       | String  | true     | To-Do 제목    |
| description | String  | false    | To-Do 설명    |
| completed   | Boolean | true     | 완료 여부     |

---

## 5. 통계

### GET /api/categories/:categoryId/statistics

**설명**

- 특정 목표 카테고리의 To-Do 달성률 조회

**Response body**

```json
{
  "total": 10,
  "completed": 7,
  "completionRate": 70
}
```

| field          | type   | required | description     |
| -------------- | ------ | -------- | --------------- |
| total          | Number | true     | 총 To-Do 개수   |
| completed      | Number | true     | 완료된 To-Do 개수 |
| completionRate | Number | true     | 달성률 (%)      |
```

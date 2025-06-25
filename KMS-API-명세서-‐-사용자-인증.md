
# 사용자 인증 API 명세서

Base URL: `/api/auth`

---

## 1. 회원가입

| 항목 | 내용 |
|------|------|
| **Method** | `POST` |
| **URL** | `/api/auth/register` |
| **Headers** | `Content-Type: application/json` |

### Request Body
```json
{
  "username": "testuser",
  "password": "1234",
  "role": "user"  // 또는 "employee"
}
```

### Response
```json
{
  "message": "회원가입이 완료되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 400 | 필수 필드 누락 또는 중복 사용자명 |
| 500 | 서버 내부 오류 |

---

## 2. 로그인

| 항목 | 내용 |
|------|------|
| **Method** | `POST` |
| **URL** | `/api/auth/login` |
| **Headers** | `Content-Type: application/json` |

### Request Body
```json
{
  "username": "testuser",
  "password": "1234"
}
```

### Response
```json
{
  "access_token": "JWT_ACCESS_TOKEN"
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 401 | 로그인 실패 (비밀번호 불일치, 사용자 없음 등) |
| 400 | username/password 누락 |

---

## 3. 내 정보 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/auth/me` |
| **Headers** | `Authorization: Bearer {access_token}` |

### Response
```json
{
  "id": 1,
  "username": "testuser",
  "role": "user",
  "employee_number": null
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 401 | 토큰 누락 또는 만료 |

---

## 4. 권한 전용 테스트 API

### 4-1. 사용자 전용

| Method | GET |
|--------|-----|
| URL | `/api/auth/user-only` |
| Header | Authorization: Bearer {user_token} |

### 4-2. 직원 전용

| Method | GET |
|--------|-----|
| URL | `/api/auth/employee-only` |
| Header | Authorization: Bearer {employee_token} |

### 4-3. 관리자 전용

| Method | GET |
|--------|-----|
| URL | `/api/auth/admin-only` |
| Header | Authorization: Bearer {admin_token} |

### 공통 Response
```json
{
  "message": "역할 전용 페이지입니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 401 | 토큰 누락 또는 만료 |
| 403 | 권한 없음 (역할 불일치) |

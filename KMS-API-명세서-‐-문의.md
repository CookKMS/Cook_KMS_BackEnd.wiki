
# 문의 (Inquiry) API 명세서

Base URL: `/api/inquiry`

---

## 1. 문의 등록

| 항목 | 내용 |
|------|------|
| **Method** | `POST` |
| **URL** | `/api/inquiry` |
| **Headers** |
| Authorization | Bearer {user_token or employee_token} |
| Content-Type | application/json |

### Request Body
```json
{
  "title": "VPN 연결 안됨",
  "content": "회사 내부망에서 VPN 연결이 되지 않습니다.",
  "category": "A01"
}
```

### Response
```json
{
  "inquiry_id": 12,
  "message": "문의가 등록되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 400 | 필수 항목 누락 |
| 401 | 인증 실패 |
| 403 | 권한 없음 (user 또는 employee만 등록 가능) |

---

## 2. 전체 문의 목록 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/inquiry` |
| **Headers** | Authorization: Bearer {token} |

### Response
```json
[
  {
    "id": 12,
    "title": "VPN 연결 안됨",
    "category": "A01",
    "status": "01",
    "created_at": "2025-06-25"
  }
]
```

---

## 3. 카테고리별 문의 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/inquiry/category/<category_code>` |
| **Headers** | Authorization: Bearer {token} |

### 예시 요청
`/api/inquiry/category/A01`

### Response
```json
[
  {
    "id": 12,
    "title": "VPN 연결 안됨",
    "status": "01"
  }
]
```

---

## 4. 문의 상세 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/inquiry/<inquiry_id>` |
| **Headers** | Authorization: Bearer {token} |

### Response
```json
{
  "id": 12,
  "title": "VPN 연결 안됨",
  "content": "...",
  "status": "01",
  "created_at": "2025-06-25"
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 404 | 문의 없음 |

---

## 5. 문의 수정 (작성자만 가능)

| 항목 | 내용 |
|------|------|
| **Method** | `PUT` |
| **URL** | `/api/inquiry/<inquiry_id>` |
| **Headers** |
| Authorization | Bearer {user_token or employee_token} |
| Content-Type | application/json |

### Request Body
```json
{
  "title": "VPN 연결 문제 (수정)",
  "content": "수정된 내용입니다.",
  "category": "A01"
}
```

### Response
```json
{
  "message": "문의가 수정되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 403 | 작성자 외 수정 불가 |
| 404 | 문의 없음 |

---

## 6. 문의 삭제 (작성자만 가능)

| 항목 | 내용 |
|------|------|
| **Method** | `DELETE` |
| **URL** | `/api/inquiry/<inquiry_id>` |
| **Headers** | Authorization: Bearer {user_token or employee_token} |

### Response
```json
{
  "message": "문의가 삭제되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 403 | 작성자 외 삭제 불가 |
| 404 | 문의 없음 |

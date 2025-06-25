
# FAQ API 명세서

Base URL: `/api/faq`

---

## 1. FAQ 등록

| 항목 | 내용 |
|------|------|
| **Method** | `POST` |
| **URL** | `/api/faq/create` |
| **Headers** |
| 키 | 값 |
|----|----|
| Authorization | Bearer {admin_token} |
| Content-Type | application/json |

### Request Body
```json
{
  "title": "VPN 설정 방법",
  "content": "VPN 연결은 ...",
  "category": "SETUP"
}
```

### Response
```json
{
  "message": "FAQ가 성공적으로 등록되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 400 | 필수 필드 누락 |
| 401 | 인증 실패 |
| 403 | 관리자 권한 아님 |

---

## 2. 전체 FAQ 목록 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/faq/` |
| **Headers** |
| Authorization | Bearer {access_token} |

### Response
```json
[
  {
    "id": 1,
    "title": "VPN 설정 방법",
    "category": "SETUP",
    "created_at": "2025-06-25"
  }
]
```

---

## 3. 카테고리별 FAQ 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/faq/category/<category_code>` |
| **Headers** |
| Authorization | Bearer {access_token} |

### 예시 요청
`/api/faq/category/SETUP`

### Response
```json
[
  {
    "id": 1,
    "title": "VPN 설정 방법",
    "category": "SETUP"
  }
]
```

---

## 4. FAQ 상세 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/faq/<faq_id>` |
| **Headers** |
| Authorization | Bearer {access_token} |

### Response
```json
{
  "id": 1,
  "title": "VPN 설정 방법",
  "content": "VPN 연결은 ...",
  "category": "SETUP"
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 404 | FAQ 없음 |

---

## 5. FAQ 수정

| 항목 | 내용 |
|------|------|
| **Method** | `PUT` |
| **URL** | `/api/faq/<faq_id>` |
| **Headers** |
| Authorization | Bearer {admin_token} |
| Content-Type | application/json |

### Request Body
```json
{
  "title": "VPN 설정 수정됨",
  "content": "VPN 연결 방법이 변경되었습니다.",
  "category": "SETUP"
}
```

### Response
```json
{
  "message": "FAQ가 수정되었습니다."
}
```

---

## 6. FAQ 삭제

| 항목 | 내용 |
|------|------|
| **Method** | `DELETE` |
| **URL** | `/api/faq/<faq_id>` |
| **Headers** |
| Authorization | Bearer {admin_token} |

### Response
```json
{
  "message": "FAQ가 삭제되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 404 | FAQ 없음 |
| 403 | 관리자만 가능 |


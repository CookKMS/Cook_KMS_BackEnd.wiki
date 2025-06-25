
# 사용자 정보 API 명세서

Base URL: `/api/users`

---

## 1. 사용자 전체 목록 조회 (관리자 전용)

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/users/` |
| **Headers** | Authorization: Bearer {admin_token} |

### Response
```json
[
  {
    "id": 1,
    "username": "admin",
    "role": "admin",
    "employee_number": null,
    "created_at": "2025-06-24T09:00:00",
    "updated_at": "2025-06-25T09:00:00"
  },
  {
    "id": 2,
    "username": "employee1",
    "role": "employee",
    "employee_number": "E001",
    "created_at": "2025-06-24T10:00:00",
    "updated_at": "2025-06-25T11:00:00"
  }
]
```

### Errors
| 코드 | 설명 |
|------|------|
| 401 | 인증 실패 |
| 403 | 관리자만 접근 가능 |

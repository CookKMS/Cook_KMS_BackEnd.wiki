
# 마이페이지 - 나의 문의 API 명세서

Base URL: `/api/my/inquiries`

---

## 1. 나의 문의 목록 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/my/inquiries` |
| **Headers** | Authorization: Bearer {user_token or employee_token} |
| **Query Parameters** |
| 파라미터 | 설명 |
|----------|------|
| page | 페이지 번호 (기본: 1) |
| size | 페이지 크기 (기본: 5) |

### Response
```json
{
  "data": [
    {
      "id": 21,
      "title": "문의 제목",
      "status": "01",
      "created_at": "2025-06-25"
    }
  ],
  "meta": {
    "page": 1,
    "size": 5,
    "total": 2
  }
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 403 | 권한 없음 또는 토큰에 사용자 정보 누락 |

---

## 2. 나의 문의 수정

| 항목 | 내용 |
|------|------|
| **Method** | `PUT` |
| **URL** | `/api/my/inquiries/<inquiry_id>` |
| **Headers** |
| Authorization | Bearer {user_token or employee_token} |
| Content-Type | application/json |

### Request Body
```json
{
  "title": "수정된 제목",
  "content": "수정된 문의 내용"
}
```

### Response
```json
{
  "message": "수정 완료"
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 400 | 수정 실패 또는 본인 아님 |
| 401 | 인증 실패 |

---

## 3. 나의 문의 삭제

| 항목 | 내용 |
|------|------|
| **Method** | `DELETE` |
| **URL** | `/api/my/inquiries/<inquiry_id>` |
| **Headers** | Authorization: Bearer {user_token or employee_token} |

### Response
```json
{
  "message": "삭제 완료"
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 400 | 삭제 실패 또는 본인 아님 |
| 401 | 인증 실패 |

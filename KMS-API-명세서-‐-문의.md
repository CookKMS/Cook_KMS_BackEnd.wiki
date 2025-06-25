
# 문의 댓글(답변) API 명세서

Base URL: `/api/inquiry`

---

## 1. 댓글 등록 (관리자 전용)

| 항목 | 내용 |
|------|------|
| **Method** | `POST` |
| **URL** | `/api/inquiry/<inquiry_id>/comment` |
| **Headers** |
| Authorization | Bearer {admin_token} |
| Content-Type | application/json |

### Request Body
```json
{
  "content": "문의에 대한 관리자 답변 내용입니다."
}
```

### Response
```json
{
  "comment_id": 1,
  "inquiry_id": 10,
  "content": "문의에 대한 관리자 답변 내용입니다.",
  "created_at": "2025-06-25T10:00:00"
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 400 | content 누락 |
| 401 | 인증 실패 |
| 403 | 관리자만 접근 가능 |
| 404 | 해당 문의 없음 |

---

## 2. 댓글 목록 조회 (모든 사용자 가능)

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/inquiry/<inquiry_id>/comments` |
| **Headers** | Authorization: Bearer {token} |

### Response
```json
[
  {
    "comment_id": 1,
    "content": "답변입니다.",
    "created_at": "2025-06-25T10:00:00"
  }
]
```

### Errors
| 코드 | 설명 |
|------|------|
| 401 | 인증 실패 |
| 404 | 문의 또는 댓글 없음 |

---

## 3. 댓글 수정 (관리자 전용)

| 항목 | 내용 |
|------|------|
| **Method** | `PUT` |
| **URL** | `/api/inquiry/comment/<comment_id>` |
| **Headers** |
| Authorization | Bearer {admin_token} |
| Content-Type | application/json |

### Request Body
```json
{
  "content": "수정된 답변 내용입니다."
}
```

### Response
```json
{
  "message": "댓글이 수정되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 400 | content 누락 |
| 401 | 인증 실패 |
| 403 | 관리자 전용 |
| 404 | 댓글 없음 |

---

## 4. 댓글 삭제 (관리자 전용)

| 항목 | 내용 |
|------|------|
| **Method** | `DELETE` |
| **URL** | `/api/inquiry/comment/<comment_id>` |
| **Headers** | Authorization: Bearer {admin_token} |

### Response
```json
{
  "message": "댓글이 삭제되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 401 | 인증 실패 |
| 403 | 관리자만 삭제 가능 |
| 404 | 댓글 없음 |

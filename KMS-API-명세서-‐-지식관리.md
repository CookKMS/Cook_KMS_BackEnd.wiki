
# 지식 문서 (Knowledge) API 명세서

Base URL: `/api/knowledge`

---

## 1. 지식 등록

| 항목 | 내용 |
|------|------|
| **Method** | `POST` |
| **URL** | `/api/knowledge/create` |
| **Headers** |
| Authorization | Bearer {employee_token or admin_token} |
| Content-Type | application/json |

### Request Body
```json
{
  "title": "지식 문서 제목",
  "content": "Markdown 형식의 본문",
  "category": "SETUP",
  "tags": ["설정", "보안"],
  "files": [15, 16]
}
```

### Response
```json
{
  "knowledge_id": 22,
  "message": "지식 문서가 등록되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 400 | 필드 누락 |
| 401 | 인증 실패 |
| 403 | 직원 또는 관리자만 등록 가능 |

---

## 2. 지식 목록 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/knowledge/` |
| **Headers** | Authorization: Bearer {employee_token or admin_token} |

### Response
```json
[
  {
    "id": 22,
    "title": "지식 문서 제목",
    "category": "SETUP",
    "created_at": "2025-06-25"
  }
]
```

---

## 3. 지식 상세 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/knowledge/<knowledge_id>` |
| **Headers** | Authorization: Bearer {employee_token or admin_token} |

### Response
```json
{
  "id": 22,
  "title": "지식 문서 제목",
  "content": "Markdown 내용",
  "tags": ["설정", "보안"],
  "category": "SETUP"
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 404 | 문서 없음 |

---

## 4. 지식 수정

| 항목 | 내용 |
|------|------|
| **Method** | `PUT` |
| **URL** | `/api/knowledge/<knowledge_id>` |
| **Headers** |
| Authorization | Bearer {employee_token or admin_token} |
| Content-Type | application/json |

### Request Body
```json
{
  "title": "수정된 제목",
  "content": "수정된 Markdown 내용",
  "category": "SETUP",
  "tags": ["수정", "보안"],
  "files": [17]
}
```

### Response
```json
{
  "message": "지식 문서가 수정되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 403 | 작성자 외 수정 불가 |
| 404 | 문서 없음 |

---

## 5. 지식 삭제

| 항목 | 내용 |
|------|------|
| **Method** | `DELETE` |
| **URL** | `/api/knowledge/<knowledge_id>` |
| **Headers** | Authorization: Bearer {employee_token or admin_token} |

### Response
```json
{
  "message": "지식 문서가 삭제되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 403 | 작성자 또는 관리자만 삭제 가능 |
| 404 | 문서 없음 |

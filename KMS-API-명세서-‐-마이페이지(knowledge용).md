
# 마이페이지 - 나의 지식 문서 API 명세서

Base URL: `/api/my/knowledge`

---

## 1. 나의 지식 문서 목록 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/my/knowledge` |
| **Headers** | Authorization: Bearer {employee_token} |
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
      "id": 31,
      "title": "사내 시스템 구성 가이드",
      "created_at": "2025-06-25"
    }
  ],
  "meta": {
    "page": 1,
    "size": 5,
    "total": 1
  }
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 403 | 권한 없음 또는 접근 불가 |

---

## 2. 나의 지식 문서 수정

| 항목 | 내용 |
|------|------|
| **Method** | `PUT` |
| **URL** | `/api/my/knowledge/<knowledge_id>` |
| **Headers** |
| Authorization | Bearer {employee_token} |
| Content-Type | application/json |

### Request Body
```json
{
  "title": "수정된 제목",
  "content": "수정된 내용"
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

## 3. 나의 지식 문서 삭제

| 항목 | 내용 |
|------|------|
| **Method** | `DELETE` |
| **URL** | `/api/my/knowledge/<knowledge_id>` |
| **Headers** | Authorization: Bearer {employee_token} |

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

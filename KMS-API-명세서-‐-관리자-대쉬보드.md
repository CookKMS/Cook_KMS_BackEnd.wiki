
# 관리자 대시보드 API 명세서 - 관리자 대쉬보드

Base URL: `/api/admin/dashboard`

---

## 1. 대시보드 요약 통계

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/admin/dashboard` |
| **Headers** | `Authorization: Bearer {admin_token}` |
| **Query Parameters** | 없음 |

### Response
```json
{
  "knowledge_total": 42,
  "inquiry_unanswered": 5,
  "faq_total": 12
}
```

### Errors
| 상태 코드 | 설명 |
|-----------|------|
| 401 | JWT 누락 또는 만료 |
| 403 | 관리자 권한 아님 |

---

## 2. 지식 문서 목록 (페이지네이션)

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/admin/dashboard/knowledge` |
| **Headers** | `Authorization: Bearer {admin_token}` |
| **Query Parameters** |
| 파라미터 | 설명 |
|-----------|------|
| page | 페이지 번호 (기본: 1) |

### Response
```json
{
  "data": [
    {
      "id": 101,
      "title": "보안 설정 가이드",
      "category": "SETUP",
      "author": "emp001",
      "created_at": "2025-06-24"
    }
  ],
  "meta": {
    "page": 1,
    "size": 5,
    "total": 27
  }
}
```

### Errors
| 상태 코드 | 설명 |
|-----------|------|
| 401 | 인증 실패 |
| 403 | 관리자 권한 없음 |

---

## 3. 문의 목록 조회 (필터 지원)

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/admin/dashboard/inquiry` |
| **Headers** | `Authorization: Bearer {admin_token}` |
| **Query Parameters** |
| 파라미터 | 설명 |
|-----------|------|
| page | 페이지 번호 (기본: 1) |
| keyword | 제목 검색 키워드 (선택) |
| category | 문의 카테고리 코드 (선택, 예: A01) |

### Response
```json
{
  "data": [
    {
      "id": 301,
      "title": "VPN 접속 오류",
      "status": "01",
      "user_id": "user003",
      "category": "A01",
      "created_at": "2025-06-22"
    }
  ],
  "meta": {
    "page": 1,
    "size": 5,
    "total": 10
  }
}
```

### Errors
| 상태 코드 | 설명 |
|-----------|------|
| 401 | 인증 실패 |
| 403 | 권한 없음 |

---

## 4. FAQ 목록 조회 (필터 지원)

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/admin/dashboard/faq` |
| **Headers** | `Authorization: Bearer {admin_token}` |
| **Query Parameters** |
| 파라미터 | 설명 |
|-----------|------|
| page | 페이지 번호 (기본: 1) |
| keyword | 제목 검색 키워드 (선택) |
| category | FAQ 카테고리 코드 (선택, 예: F01) |

### Response
```json
{
  "data": [
    {
      "id": 401,
      "title": "비밀번호 초기화 방법",
      "category": "F01",
      "created_at": "2025-06-20"
    }
  ],
  "meta": {
    "page": 1,
    "size": 5,
    "total": 8
  }
}
```

### Errors
| 상태 코드 | 설명 |
|-----------|------|
| 401 | 인증 실패 |
| 403 | 관리자 아님 |

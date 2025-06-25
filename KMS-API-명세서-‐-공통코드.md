
# 공통 코드 조회 API 명세서

Base URL: `/api/common`

---

## 1. 공통 코드 목록 조회

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/common/codes` |
| **Headers** | `Authorization: Bearer {access_token}` |
| **Query Parameters** |
| 파라미터 | 설명 |
|----------|------|
| `type` | 공통 코드 타입 (필수) ex: `answer_status`, `inquiry_category`, `faq_category` |

### Response
```json
[
  {
    "key": "01",
    "value": "대기중"
  },
  {
    "key": "02",
    "value": "답변완료"
  }
]
```

### Errors
| 상태 코드 | 설명 |
|-----------|------|
| 400 | `type` 파라미터 누락 |
| 401 | 인증 실패 (JWT 없음 또는 만료됨) |

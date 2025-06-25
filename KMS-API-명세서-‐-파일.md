
# 파일 API 명세서

Base URL: `/api/file`

---

## 1. 파일 업로드

| 항목 | 내용 |
|------|------|
| **Method** | `POST` |
| **URL** | `/api/file/upload` |
| **Headers** |
| 키 | 값 |
|----|----|
| Authorization | Bearer {token} |
| Content-Type | multipart/form-data |

### Form Data
- `file`: 업로드할 파일

### Response
```json
{
  "file_id": 15,
  "url": "/api/file/download/15"
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 400 | 파일 누락 |
| 401 | 인증 실패 |
| 413 | 파일 크기 초과 |

---

## 2. 파일 다운로드

| 항목 | 내용 |
|------|------|
| **Method** | `GET` |
| **URL** | `/api/file/download/<file_id>` |
| **Headers** | Authorization: Bearer {token} |

### Response
- 파일 자체 (Content-Disposition: attachment)

### Errors
| 코드 | 설명 |
|------|------|
| 401 | 인증 실패 |
| 404 | 파일 없음 |

---

## 3. 파일 삭제

| 항목 | 내용 |
|------|------|
| **Method** | `DELETE` |
| **URL** | `/api/file/<file_id>` |
| **Headers** | Authorization: Bearer {token} |

### Response
```json
{
  "message": "파일이 삭제되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 401 | 인증 실패 |
| 403 | 삭제 권한 없음 |
| 404 | 파일 없음 |

---

## 4. 파일 교체 (재업로드)

| 항목 | 내용 |
|------|------|
| **Method** | `PUT` |
| **URL** | `/api/file/<file_id>/replace` |
| **Headers** |
| 키 | 값 |
|----|----|
| Authorization | Bearer {token} |
| Content-Type | multipart/form-data |

### Form Data
- `file`: 새로 교체할 파일

### Response
```json
{
  "file_id": 15,
  "message": "파일이 교체되었습니다."
}
```

### Errors
| 코드 | 설명 |
|------|------|
| 400 | 파일 누락 |
| 401 | 인증 실패 |
| 403 | 교체 권한 없음 |
| 404 | 기존 파일 없음 |

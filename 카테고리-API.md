### 카테고리 목록 조회
- **Endpoint: GET /api/categories**

- Header

| key | value |
|:---:|:-----:|
| uid | 837DFH97DFJKE8 |

- Response
  - status code: 200
```json
{
    "code": 200,
    "message": "카테고리 정보 조회 완료",
    "data": [
        {
            "id": 1,
            "name": "음식"
        },
        {
            "id": 2,
            "name": "장소"
        },
        {
            "id": 3,
            "name": "활동"
        },
        {
            "id": 4,
            "name": "기타"
        }
    ]
}
```

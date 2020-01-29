### 럽킷 목록 조회
- **Endpoint: GET /api/luvkets**

- Header

| key | value |
|:---:|:-----:|
| uid | 837DFH97DFJKE8 |

- Request Param

| key | value | description |
|:---:|:-----:|:-----------:|
| page | 0 | 
| title | d | |
| categoryIds | 1,2,3 |  |

- Response
  - status code: 200
```json
{
  "code": 200,
  "message": "럽킷 목록 조회",
  "data": [
    {
      "user_id": 2,
      "title": "title",
      "category_id": 1,
      "status": "OK",
      "public_open": true
    }
  ]
}
```

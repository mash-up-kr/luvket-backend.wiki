### 상대방 초대 토큰 발급
- **Endpoint: POST /api/invites/**

- Header

| key | value |
|:---:|:-----:|
| uid | 837DFH97DFJKE8 |


- Response
  - status code: 200
```json
{
  "code": 200,
  "msg": "초대 토큰 발급 성공",
  "data": {
    "token": "0FE57B2CA5"
  }
}
```

### 초대토큰으로 상대방 정보 조회 API
- **Endpoint: POST /api/invites/{token}**

- Header

| key | value |
|:---:|:-----:|
| uid | 837DFH97DFJKE8 |


- Response
  - status code: 200
```json
{
    "code": 200,
    "message": "초대한 사용자 정보",
    "data": {
        "name": "이름",
        "profileImageUrl": ""
    }
}
```

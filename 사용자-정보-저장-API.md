### 최초 로그인 후 사용자 정보 저장

- **Endpoint: POST /api/users/**

- Body

  | key               | value                         |
  | ----------------- | ----------------------------- |
  | uid               | 837DFH97DFJKE8                |
  | email             | luvket@gmail.com              |
  | name              | luv___ket                     |
  | profile_image_url | 837DFHwef97DFJKE8!_@SdEOjdksq |

  - example

  ```json
  {  
    "uid":"837DFH97DFJKE8",
    "email": "luvket@gmail.com",
    "name": "luv___ket",
    "profile_image_url": "837DFHwef97DFJKE8!_@SdEOjdksq"
  }
  ```

- Response

  - status code: 200

  ```json
  {
    "code": 200,
    "message": "사용자 생성 성공",
    "data":{
    "id": 10,
    "name": "luv___ket",
    "profile_image_url": "837DFHwef97DFJKE8!_@SdEOjdksq"
    }
  }
  ```







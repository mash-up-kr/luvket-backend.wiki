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

  // 응답부분을 LuvketResponse 를 이용해서 해보려고 했는데 응답의 data 부분에 어떤 걸 보내줘야하는지 고민이 되네요... UserSaveResponseDto 를 하나 만들어서 하는데 어떤걸 보내야되는걸까요...? 
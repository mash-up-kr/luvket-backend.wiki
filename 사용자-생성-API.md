### 최초 로그인 후 사용자 정보 저장

- **URL**

  **/api/users**

- **Method:**

   `POST`

- **Data Params**
  
  <*전부 Optional 이지만 추후 몇몇은 Required 로 변경될 가능성 있음*>

  **Optional:**

  `uid=[String]`

  `email=[String]`

  `name=[String]`

  `profile_image_url=[String]`

  - example

  ```json
  {  
    "uid":"837DFH97DFJKE8",
    "email": "luvket@gmail.com",
    "name": "luv___ket",
    "profile_image_url": "837DFHwef97DFJKE8!_@SdEOjdksq"
  }
  ```

- **Success Response:**

  - status code: 200
  - example 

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

  
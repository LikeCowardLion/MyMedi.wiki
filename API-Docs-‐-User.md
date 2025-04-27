# API Documentation

## Endpoints

### 1. Login

**\- 로그인**
- **Endpoint:** `/user/login`
- **Method:** `POST`
- **Request:**
    - `emailId` : String
    - `password` : String
- **ReqeustExample**
```json
{
    "emailId" : "user4@naver.com",
    "password" : "user4"
}
```
- **Response:**
    - `success` : Boolean
    - `message` : String
    - `userInfo` : User(userId, image, nickname, gender, age, tall, weight)
      - `userId` : String
      - `image` : String
      - `nickname` : String
      - `gender` : String
      - `age` : Int
      - `tall` : Int
      - `weight` : Int
- **Response Success Example**

```json
{
    "userInfo": {
        "userId": "6c48a8c5-f581-4e1f-99c8-4bd7191e500d",
        "image": "",
        "nickname": "유저4",
        "gender": "FEMALE",
        "age": 40,
        "tall": 163,
        "weight": 63
    },
    "success": true,
    "message": "유저 로그인 성공"
}
```
- **Response Failure Example**

```json
{
    "userInfo": null,
    "success": false,
    "message": "유저 로그인 실패"
}
```

### 2. Save User

**\- 유저 생성**

- **Endpoint:** `/user/register`
- **Method:** `POST`
- **Request:**
    - `emailId` : String
    - `password` : String
    - `nickname` : String
    - `gender` : String
    - `age` : Int
    - `tall` : Int
    - `weight` : Int
- **Request Example**
```json
{
    "emailId" : "user4@naver.com",
    "password" : "user4",
    "nickname" : "유저4",
    "gender" : "FEMALE",
    "age" : 40,
    "tall" : 163,
    "weight" : 63
}
```
- **Response:**
    - `success` : Boolean
    - `message` : String
    - `userId` : UUID
- **Response Success Example`
```json
{
    "success": true,
    "message": "유저 생성 성공",
    "userId": "6c48a8c5-f581-4e1f-99c8-4bd7191e500d"
}
```
- **Response Failure Example`
```json
{
    "success": false,
    "message": "유저 생성 실패",
    "userId": null
}
```

### 3. Update User

**\- 유저 수정**

- **Endpoint:** `/user`
- **Method:** `PUT`
- **Request:**
    - `userId` : UUID
    - `nickname` : String
    - `gender` : Int
    - `age` : Int
    - `tall` : Int
    - `weight` : Int
- **Request Example**
```json
{
    "userId" : "626fadb9-606e-4cb3-8a7e-da55cdcd42a4",
    "nickname" : "야옹2",
    "gender" : "FEMALE",
    "age" : 23,
    "tall" : 155,
    "weight" : 45
}
```
- **Response:**
    - `success` : Boolean
    - `message` : String
    - `userId` : UUID
- **Response Success Example`
```json
{
    "success": true,
    "message": "유저 수정 성공",
    "userId": "626fadb9-606e-4cb3-8a7e-da55cdcd42a4"
}
```
- **Response Failure Example`
```json
{
    "success": false,
    "message": "유저 수정 실패",
    "userId": null
}
```

### 4. Delete User

**\- 유저 삭제**

- **Endpoint:** `/user`
- **Method:** `DELETE`
- **Request:**
    - `userId` : UUID
- **Request Example**
```json
{
    "userId" : "c4bc08c5-8742-4c82-9ed7-5c7022856229"
}
```
- **Response:**
    - `success` : Boolean
    - `message` : String
- **Response Example:**
- Response Success Example

```json
{
    "success": true,
    "message": "유저 삭제 성공"
}
```

- Response Failure Example

```json
{
    "success": false,
    "message": "유저 삭제 실패"
}
```

# API Documentation

## Endpoints

### 1. Login

**\- 로그인**
- **Endpoint:** `/user/login`
- **Method:** `POST`
- **Request:**
    - `emailId` : String
    - `password` : String
- **Response:**
    - `success` : Boolean
    - `message` : String
- Response Success Example

```json
{
    "success": true,
    "message": "user login success"
}
```
- Response Failure Example

```json
{
    "success": false,
    "message": "user login failure"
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
    - `gender` : Int
    - `age` : Int
    - `tall` : Int
    - `weight` : Int
- **Request Example`
```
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
```
{
    "success": true,
    "message": "유저 생성 성공",
    "userId": "6c48a8c5-f581-4e1f-99c8-4bd7191e500d"
}
```
- **Response Failure Example`
```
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
```
- **Request Example`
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
```
{
    "success": true,
    "message": "유저 수정 성공",
    "userId": "626fadb9-606e-4cb3-8a7e-da55cdcd42a4"
}
```
- **Response Failure Example`
```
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
- **Response:**
    - `success` : Boolean
    - `message` : String
- **Response Example:**
- Response Success Example

```json
{
    "success": true,
    "message": "user delete success"
}
```

- Response Failure Example

```json
{
    "success": false,
    "message": "user delete failure"
}
```

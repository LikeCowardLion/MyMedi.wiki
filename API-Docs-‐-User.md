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
    - `sex` : Int
    - `age` : Int
    - `tall` : Int
    - `weight` : Int
- **Response:**
    - `success` : Boolean
    - `message` : String
    - `userId` : UUID

### 3. Update User

**\- 유저 수정**

- **Endpoint:** `/user`
- **Method:** `PUT`
- **Request:**
    - `userId` : UUID
    - `emailId` : String
    - `password` : String
    - `image` : String
    - `nickname` : String
    - `sex` : Int
    - `age` : Int
    - `tall` : Int
    - `weight` : Int
- **Response:**
    - `success` : Boolean
    - `message` : String
    - `userId` : UUID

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

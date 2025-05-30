# API Documentation

## Endpoints

### 1. Get All Game
**\- 게임 전체 조회**

- **EndPoint:** `/game/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `gameList`: Game (gameId, title, category) 
    - `gameId`: UUID (unique)
    - `title`: String
    - `category`: String
- **Response Success Example**
```json
{
    "success": true,
    "gameList": [
        {
            "gameId": "8c1f02b9-4d90-4aa8-981d-2f02f7a9e2f3",
            "title": "행글라이딩",
            "category": "FLEXIBILITY"
        },
        "..."
    ],
    "message": "게임 전체 조회 성공"
}
```
- **Response Failure Example**
```json
{
    "gameList": null,
    "success": false,
    "message": "게임 전체 조회 실패"
}
```

### 2. Get Recommended Game
**\- 추천 게임 조회**

- **EndPoint:** `/game/recommend/user/{userId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `gameInfo`: Game (gameId, title, category) 
    - `gameId`: UUID (unique)
    - `title`: String
    - `category`: String

### 3. Save Game
**\- 게임 저장**

**category Enum 타입 : `GROSS_MOTOR`, `FINE_MOTOR`, `FLEXIBILITY`**
- **EndPoint:** `/game`
- **Method:** `POST`
- **Request:** 
  `title` : String
  `category` : String
- **Request Example**
```json
{
    "title" : "풋 컬링",
    "category" : "GROSS_MOTOR"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `gameId` : UUID
- **Response Success Example**
```json
{
    "gameId": "f43cb81c-5124-4270-a9da-cc8e086676df",
    "success": true,
    "message": "게임 저장 성공"
}
```
- **Response Failure Example**
```json
{
    "gameId": null,
    "success": false,
    "message": "게임 저장 실패"
}
```
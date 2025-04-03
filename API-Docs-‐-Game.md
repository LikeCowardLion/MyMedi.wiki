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
  - `gameInfo`: Game (gameId, title, category) 
    - `gameId`: UUID (unique)
    - `title`: String
    - `category`: String

### 2. Get Result Count
**\- 결과 횟수 조회**

- **EndPoint:** `/result/count`
- **Method:** `GET`
- **Request:**
    - `userId`: UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `gameInfo`: Integer //...
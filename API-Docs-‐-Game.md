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
- **EndPoint:** `/game`
- **Method:** `POST`
- **Request:** 
  `title` : String
  `category` : String
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `gameId` : UUID
# API Documentation

## Endpoints

### 1. Get Result Count
**\- 결과 횟수 조회**

- **EndPoint:** `/result/count/user/{userId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `resultCount`: Integer

### 2. Get Month Result
**\- 월간 결과 조회**

- **EndPoint:** `/result/month`
- **Method:** `POST`
- **Request:**
    - `userId`: UUID
    - `gameId`: UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `dayResultList`: dayResult (date, dayResultCount, category, title, startedAt, finishedAt)
    - `date`: Integer
    - `dayResultCount`: Integer
    - `detailResultList`: detailResult (category, title, startedAt, finishedAt)
      - `category`: String
      - `title`: String
      - `startedAt`: String
      - `finishedAt`: String
- **Response Success Example:**
```json
{
    "success": true,
    "message": "월간 결과 조회 성공",
    "dayResultList": [
        {
            "date": 1,
            "dayResultCount": 5,,
            "detailResultList": [
                {
                    "category": "소근육",
                    "title": "자동차 핸들링",
                    "startedAt": "09:00",
                    "finishedAt": "09:20"
                },
                {
                    "category": "소근육",
                    "title": "자동차 핸들링",
                    "startedAt": "09:30",
                    "finishedAt": "09:41"
                },
                "..."
            ]

        },
       "..."
    ]
}
```

### 3. Get Week Result
**\- 주간 결과 조회**

- **EndPoint:** `/result/week`
- **Method:** `POST`
- **Request:**
    - `userId`: UUID
    - `gameId`: UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `resultList`: Result (date, bestScore)
    - `date`: String
    - `bestScore`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "message": "주간 결과 조회 성공",
    "resultList": [
        {
            "date": "3/2",
            "bestScore": 70
        },
        {
            "date": "3/3",
            "bestScore": 73
        },
       "..."
    ]
}
```

### 4. Get Detail Result
**\- 상세 결과 조회**

- **EndPoint:** `/result/detail`
- **Method:** `POST`
- **Request:**
    - `userId`: UUID
    - `gameId`: UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `userBestScore`: Integer
  - `userAvgScore`: Integer
  - `ageGroupAvgScore`: Integer

### 5. Get All Rank
**\- 랭킹 조회**

- **EndPoint:** `/rank`
- **Method:** `POST`
- **Request:**
    - `userId`: UUID
    - `gameId`: UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `userResultInfo`: Result(rank, nickname, age, date, score)
    - `rank`: Integer
    - `nickname`: String
    - `age`: Integer
    - `date`: String
    - `score`: Integer

### 6. Save Result
**\- 결과 저장**

- **EndPoint:** `/result`
- **Method:** `POST`
- **Request:**
    - `userId`: UUID
    - `gameId`: UUID
    - `score`: Integer
    - `startedAt`: String
    - `finishedAt`: String
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `resultId`: UUID
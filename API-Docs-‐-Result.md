# API Documentation

## Endpoints

### 1. Get Result Count
**\- 결과 횟수 조회**

- **EndPoint:** `/user/{userId}/result/count`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `resultCount`: Integer
- **Response Success Example**
```
{
    "success": true,
    "count": 5,
    "message": "결과 횟수 조회 성공"
}
```
- **Response Failure Example**
```
{
    "success": false,
    "count": null,
    "message": "결과 횟수 조회 실패"
}
```

### 2. Get Month Result
**\- 월간 결과 조회**

- **EndPoint:** `/user/{userId}/result/month/{year}/{month}`
- **Method:** `GET`
- **Request:** None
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
                    "title": "Hangliding",
                    "category": "FLEXIBILITY",
                    "startedAt": "13:10",
                    "finishedAt": "13:11"
                },
                {
                    "title": "Hangliding",
                    "category": "FLEXIBILITY",
                    "startedAt": "14:33",
                    "finishedAt": "14:34"
                }
                "..."
            ]

        },
       "..."
    ]
}
```

- **Response Failure Example:**
```json
{
    "success": false,
    "message": "월간 결과 조회 실패",
    "dayResultList": null
}
```

### 3. Get Week Result
**\- 주간 결과 조회**

- **EndPoint:** `/user/{userId}/result/week/{gameId}`
- **Method:** `GET`
- **Request:** None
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
            "date": "04/29",
            "bestScore": 120
        },
        {
            "date": "04/28",
            "bestScore": 110
        },
        {
            "date": "04/27",
            "bestScore": 80
        },
       "..."
    ]
}
```

- **Response Failure Example:**
```json
{
    "success": false,
    "message": "주간 결과 조회 실패",
    "resultList": null
}
```

### 4. Get Statistic Result
**\- 결과 통계 조회**

- **EndPoint:** `/user/{userId}/result/statistic/{gameId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `statisticInfo`: Statistic(userAvgScore, ageGroupAvgScore)
    - `userBestScore`: Integer
    - `userAvgScore`: Integer
    - `ageGroupAvgScore`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "statisticInfo": {
        "userBestScore": 120,
        "userAvgScore": 68.0,
        "ageGroupAvgScore": 73.0
    },
    "message": "결과 통계 조회 성공"
}
```

- **Response Failure Example:**
```json
{
    "success": true,
    "message": "결과 통계 조회 실패",
    "statisticInfo": null
}
```

### 5. Get All Statistic Result // 이거 없었는데 아무도 몰랐군 !
**\- 결과 통계 전체 조회**

- **EndPoint:** `/user/{userId}/result/statistic`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `statisticList`: Statistic(gameId, userAvgScore, ageGroupAvgScore)
    - `gameId`: UUID
    - `userAvgScore`: Integer
    - `ageGroupAvgScore`: Integer

- **Response Success Example:**
```json
{
    "success": true,
    "statisticList": [
        {
            "gameId": "8c1f02b9-4d90-4aa8-981d-2f02f7a9e2f3",
            "userAvgScore": 68.0,
            "ageGroupAvgScore": 73.0
        },
        {
            "gameId": "68bd94d0-d999-4fe9-86f0-34a09fbd3879",
            "userAvgScore": 0.0,
            "ageGroupAvgScore": 0.0
        },
        {
            "gameId": "a699ac38-9f5e-4e0e-9022-76e9ec0d961e",
            "userAvgScore": 0.0,
            "ageGroupAvgScore": 0.0
        },
        "..."
    ],
    "message": "결과 통계 전체 조회 성공"
}
```

- **Response Failure Example:**
```json
{
    "success": true,
    "message": "결과 통계 전체 조회 실패",
    "statisticList": null
}
```

### 6. Get Rank Result
**\- 결과 랭킹 전체 조회**

- **EndPoint:** `/user/{userId}/result/rank/{gameId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `rankInfo`: Rank(userResultInfo, resultList)
    - `userResultInfo`: Result(rank, nickname, age, date, score)
      - `rank`: Integer
      - `nickname`: String
      - `age`: String
      - `date`: String
      - `score`: Integer
    - `resultList`: Result(rank, nickname, age, date, score)
      - `rank`: Integer
      - `nickname`: String
      - `age`: String
      - `date`: String
      - `score`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "rankInfo": {
        "userResultInfo": {
            "rank": 6,
            "nickname": "유저4",
            "age": "40대",
            "date": "2025.04.27",
            "score": 110
        },
        "resultList": [
            {
                "rank": 1,
                "nickname": "hello",
                "age": "40대",
                "date": "2025.04.29",
                "score": 120
            },
            {
                "rank": 2,
                "nickname": "hello",
                "age": "40대",
                "date": "2025.04.29",
                "score": 110
            },
            "..."
        ],
    }
    "message": "결과 랭킹 전체 조회 성공"
}
```

- **Response Failure Example:**
```json
{
    "success": true,
    "message": "결과 랭킹 전체 조회 실패",
    "rankInfo": null
}
```

### 7. Save Result
**\- 결과 저장**

- **EndPoint:** `/user/{userId}/result`
- **Method:** `POST`
- **Request:**
    - `userId`: UUID
    - `gameId`: UUID
    - `score`: Integer
    - `startedAt`: String
    - `finishedAt`: String
- **Request Example**
```
{
    "gameId" : "8c1f02b9-4d90-4aa8-981d-2f02f7a9e2f3",
    "userId" : "a6c92e61-2d4e-4d5f-8b11-77e6c4a9be89",
    "score" : 70,
    "startedAt" : "2025-04-28 13:10:33",
    "finishedAt" : "2025-04-28 13:11:48"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `resultId`: UUID
- **Response Success Example**
```
{
    "resultId": "fb3273ce-e8e5-4dbf-8ec2-fa557bb10e97",
    "success":  true,
    "message": "결과 저장 성공"
}
```
- **Response Failure Example**
```
{
    "resultId": null,
    "success": false,
    "message": "결과 저장 실패"
}
```
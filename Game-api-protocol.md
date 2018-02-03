# Get Player Info In Game

## Request
- endpoint: GET /finder/player/{nickname}
- header

| Key | Value | Type | Info |
|-----|-------|------|------|
| session-token | askfziouh&%=as | string | 세션토큰 |

## Response
### Success
- status code: 200
- body

| Key | Value | Type | Info |
|-----|-----|-----|-----|
| nickname | Zookeeper | string | 플레이어의 닉네임 |
| tier | BRONZE | string | 플레이어의 티어 |
| score | 0 | int | 플레이어의 점수 |
| history | data | json object | 플레이어의 히스토리 정보 |
| weapon | [ knife, gun ] | json array | 플레이어의 무기 정보 |
| point | 0 | int | 플레이어의 포인트 |

> history data

| Key | Value | Type | Info |
|-----|-----|-----|-----|
| win | 12 | int | 승리 횟수 |
| lose | 2 | int | 패배 횟수 |
| oneShot | 123 | int | 한번에 적을 찾는 미션 달성 횟수|
| finder | 125 | int | 짧은 시간안에 적을 찾는 미션 달성 횟수 |
| lastWeekRank | 0 | int | 플레이어의 랭크(ref: 한판도 실행하지 않았으면 0) |

> weapon data

| Key | Value | Type | Info |
|-----|-----|-----|-----|
| name | knife | string | 무기 이름 |
| damage | 50 | int | 무기 데미지 |
| price | 100 | int | 무기 가격 |
| usableCount | 1 | int | 무기 보유량 |

### Fail
- body

| Key | Value | Type | Info |
|-----|-----|-----|-----|
| code | 409 | int | 에러 코드 |
| message | 토큰이 만료 되었습니다. | string | 에러 메시지 |

## Fail이 될 수 있는 경우
### 400 : BAD_REQUEST
- path variable이 null일 경우

### 404 : NOT FOUND
- 해당 닉네임을 가진 플레이어가 없을 경우

### 409 : UNAUTHORIZED
- header에 토큰이 없거나 만료일 경우

### 500 : INTERNAL SERVER ERROR
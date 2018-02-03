# Deal Item

## Request
- endpoint: POST /finder/shop
- header

| Key | Value | Type | Info |
|-----|-------|------|------|
| session-token | askfziouh&%=as | string | 세션토큰 |
| userId | gksxodnd007 | string | 아이디 |

- body

| Key | Value | Type | Info |
|-----|-------|------|------|
| nickname | Zookeeper | string | 플레이어 닉네임 |
| item | knife | string | 아이템 이름 |
| count | 2 | int | 아이템 이용권 횟수 |

> count 값이 음수일 경우 판매로 인식

## Response
### Success
- status code: 200
- body

| Key | Value | Type | Info |
|-----|-----|-----|-----|
| nickname | Zookeeper | string | 플레이어의 닉네임 |
| weapons | [ knife, gun ] | json array | 아이템 목록 |
| point | 0 | int | 플레이어의 포인트 |

### example
```json
{
    "nickname": "zookeeper",
    "weapons": [
        {
            "name": "knife",
            "damage": 50,
            "price": 100,
            "usableCount": 3
        },
        {
            "name": "gun",
            "damage": 100,
            "price": 200,
            "usableCount": 3
        }
    ],
    "point": 100
}
```
### Fail
| Key | Value | Type | Info |
|-----|-----|-----|-----|
| code | 409 | int | 에러 코드 |
| message | 포인트가 부족합니다 | string | 에러 메시지 |

## Fail이 될 수 있는경우
### 404 : BAD_REQUEST
- body의 parameter form규격이 맞지 않을경우

### 409 : UNAUTHORIZED
- 토큰 값이 만료 됐을 경우
- 포인트가 부족할 경우

### 500 : INTERNAL SERVER ERROR

# Get Shop's Item List

## Request
- endpoint: GET /finder/shop/item?count={count}&cursor={cursor}
- header

| Key | Value | Type | Info |
|-----|-------|------|------|
| session-token | askfziouh&%=as | string | 세션토큰 |

## Response
### Success
| Key | Value | Type | Info |
|-----|-----|-----|-----|
| cursor | 10 | int | 다음 페이지 토큰 |
| totalCount | 20 | int | item의 총 갯수 |
| data | [{item1}, {item2}] | json Array | item의 데이터들 |
### Fail
| Key | Value | Type | Info |
|-----|-----|-----|-----|
| code | 400 | int | 상태 코드 |
| message | 닉네임을 입력해주세요 | string | 에러 메시지 |

## Fail 이 될 수 있는 경우
### 401 : UNAUTHORIZED
- header에 토큰값이 없거나 만료 되었을 경우

### 500 : INTERNAL SERVER ERROR

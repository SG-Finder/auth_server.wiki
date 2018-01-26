![이벤트 순서도](https://drive.google.com/drive/folders/1JAMcAJwclBHTDdT_mNNGgVXyfFs0dVG5)
## Server On Event

### event-name : connection
- required data : x

### event-name : ack
- required data :

```json
{
    "session_token" : "ajcihgasij913=",
    "userId" : "gksxodnd007"
}
```

### event-name : ready
- required data : x

### event-name : disconnect
- required data : x

### event-name : gameStart
- required data : x

### event-name : sendMessage
- required data :

```json
{
    "message": "안녕 나는 코딩하는 오징어야"
}
```

## Server Emit Event

### event-name : authorized
- send data :
- success인 경우

```json
{
    "permit" : "true"
}
```

- fail인 경우

```json
{
    "permit" : "false",
    "afterEvent" : "disconnect"
}
```

### event-name : getData
- send data :
- success인 경우

```json
{
    "dataAccess" : "true"
}
```

- fail인 경우

```json
{
    "dataAccess" : "false",
    "afterEvent" : "disconnect"
}
```

### event-name : entry
- send data :

```json
{
    "entryUser" : "gksxodnd1",
    "entryUserScore" : 152,
    "entryUserTier" : "BRONZE"
}
```

### event-name : leave
- send data : 

```json
{
    "leaveUser": "gksxodnd1"
    "leaveUserScore" : 152,
    "leaveUserTier" : "BRONZE"
}
```

### event-name : matchingResult
- send data :

```json
{
    "playersId" : {
        "playerA" : "gksxodnd007",
        "playerB" : "gksxodnd1"
    }
    "roomId" : "dkasjohf-39"
}   
```

### event-name : disconnect
- send data : x
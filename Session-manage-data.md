## Session Data in Redis

| key | value |
|:---:|:------|
| session:token:userId | data |

### data format
- table

| ip | signin_at | last_updated_at |
|:--:|:---------:|:---------------:|
| 0:0:0:0:0:0:0:1 | 2018-01-19T02:39:21 | 2018-01-19T02:40:23 |

- json

```json
{
    "ip": "0:0:0:0:0:0:0:1",
    "signin_at" : "2018-01-19T02:39:21",
    "last_updated_at" : "2018-01-19T02:40:23"
}
```

### Request available object's papers example
`GET https://ml_test.aitrading.com/api/v1/objects/algorithms`

### Params
_none_

### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": [
    "Korobov-1",
    "Denis-1"
  ],
  "message": "Papers retrieved successfully"
}
```


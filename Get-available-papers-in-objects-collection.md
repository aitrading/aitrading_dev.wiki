
### Request available object's papers example
`GET https://ml_test.aitrading.com/api/v1/objects/papers`

### Params
_none_

### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": [
    "aapl",
    "googl"
  ],
  "message": "Papers retrieved successfully"
}
```


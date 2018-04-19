
### Request Rates Example
`GET https://ml_test.aitrading.com/api/v1/objects/types`

### Params
| Param         | Description                        | Example                   | Required   | Default
| ------------- |------------------------------------| :------------------------:|:----------:|:-------------:|
| paper         | Filter types by paper              | aapl                      |            |               |

### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": [
    "hs",
    "lines",
    "head-and-shoulders"
  ],
  "message": "Types retrieved successfully"
}
```


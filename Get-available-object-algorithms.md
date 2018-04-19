
### Request algorithms example
`GET https://ml_test.aitrading.com/api/v1/objects/algorithms`

### Params
| Param         | Description                        | Example                   | Required   | Default
| ------------- |------------------------------------| :------------------------:|:----------:|:-------------:|
| type          | Filter algorithms by type          | lines                     |   *        |               |
| paper         | Filter algorithms by paper         | aapl                      |            |               |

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
  "message": "Algorithms retrieved successfully"
}
```



### Request available quotes endpoint
`GET /api/v1/quotes/list`

### Params
| Param         | Description                        | Example                   | Required   | Default
| ------------- |------------------------------------| :------------------------:|:----------:|:-------------:|
| source        | Markets source. Default: rates. Available: rates, binance  | binance |             |    rates   |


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


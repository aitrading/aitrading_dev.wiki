### Delete one object by criteria
`POST https://ml_test.aitrading.com/api/v1/objects/delete`

You can use any of the criterias below

### Params
| Param         | Description     | Type               | Example                   | Required   | Default     
| ------------- |-----------------|--------------------| :------------------------:|:----------:|:-----------:|
| name          | Object name     | string             | figure1                   |           |             |
| dateFrom      | Date range start | datetime string  | 2018-01-01 01:05:26        |           |             |
| dateTo      | Date range end   | datetime string    | 2018-01-02 01:05:26        |           |             |
| type          | Type of the object | string [A-Za-z0-9-] |    head-and-shoulders |           |             |
| algorithm      | Algorithm of the object | string [A-Za-z0-9-] | Korobov-1       |           |             |

### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": null,
  "message": "Objects was deleted successfully"
}
```


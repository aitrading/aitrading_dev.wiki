### Save ML Object
`POST /api/v1/objects/store`


### Params
| Param         | Description     | Type               | Example                   | Required   | Default     
| ------------- |-----------------|--------------------| :------------------------:|:----------:|:-----------:|
| name          | Object name     | string [A-Za-z0-9-]            | figure1                   |   *        |             |
| data          | Object's data   | valid JSON string  | [ {"x":1, "y":2},{"x":3, "y":4} ] |  * |             |
| source        | Financial data source |  string      | binance                   |          |      rates            |
| dependsOn     | Data source of dependent quotes. See [available quotes values](https://github.com/aitrading/aitrtading_dev/wiki/Get-Stock-Time-Series-Data#available-rates-pairs)|string|   aapl |    *     |   |
| dateFrom      | Date range start | datetime string  | 2018-01-01 01:05:26        |   *        |             |
| dateTo      | Date range end   | datetime string    | 2018-01-02 01:05:26        |   *        |             |
| type          | Type of the object | string [A-Za-z0-9-] |    head-and-shoulders |   *        |             |
| algorithm      | Algorithm of the object | string [A-Za-z0-9-] | Korobov-1       |   *        |             |
| published    | Is the object published | bool         | false                    |            |    false    |

Поле `name` - уникально. Если объект с таким имененм уже есть, то объект редактируется, а не создаётся. 

Объекты с `published = true` становятся immutable блокируются для редактирования. 

### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": null,
  "message": "Object saved successfully"
}
```


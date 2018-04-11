### Save ML Object
`POST http://ml.test.aitrading.com/api/v1/objects/store`


### Params
| Param         | Description     | Type               | Example                   | Required   | Default     
| ------------- |-----------------|--------------------| :------------------------:|:----------:|:-----------:|
| name          | Object name     | string             | figure1                   |   *        |             |
| data          | Object's data   | valid JSON string  | [ {"x":1, "y":2},{"x":3, "y":4} ] |  * |             |
| dependsOn     | Data source of dependent quotes|string|   eurusd                 |   *        |             |
| dateFrom      | Date range start | datetime string  | 2018-01-01 01:05:26        |   *        |             |
| dateFrom      | Date range end   | datetime string    | 2018-01-02 01:05:26      |   *        |             |
| name          | Unique name of the object | string [A-Za-z0-9-] | exampleObject  |   *        |             |
| type          | Type of the object | string [A-Za-z0-9-] |    head-and-shoulders |   *        |             |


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


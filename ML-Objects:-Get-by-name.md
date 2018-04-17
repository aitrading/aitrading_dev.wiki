### Get ML Object by it's name
`GET https://ml_test.aitrading.com/api/v1/objects/get-by-name?name=lines`


### Params
| Param         | Description     | Type                 | Example                   | Required   
| ------------- |-----------------|----------------------| :------------------------:|:----------:|
| name          | Object name     | string [A-Za-z0-9-]  | figure1                   |   *        |     



### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": [
    {
      "_id": {
        "$oid": "5ac1d9a5dc5f165303e6f53c"
      },
      "name": "figure1",
      "dependsOn": "audjpy",
      "dateFrom": "2018-01-01 01:05:26",
      "dateTo": "2018-01-02 01:05:27",
      "type": "head-and-shoulders",
      "data": {
        "x": 1,
        "y": 2
      }
    }
  ],
  "message": "Object retrieved successfully"
}
```

See description of an object attributes [here](https://github.com/aitrading/aitrading_ml/wiki/ML-Objects:-Store) 
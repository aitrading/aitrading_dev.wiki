### Get ML Object by any params
`GET /api/v1/objects/query?type=ThreeLineStrike`


### Available Params
| Param         | Description     | Type                 | Example                 | Required   
| ------------- |-----------------|----------------------| :----------------------:|:--------:|
| _id           | Object ID       | string               | 5acdfded723f2c8540369c5a|          |             |
| name          | Object name     | string               | figure1                 |          |             |
| dependsOn     | Data source of dependent quotes|string|   eurusd                 |          |             |
| dateFrom      | Date range start | datetime string  | 2018-01-01 01:05:26        |          |             |
| dateTo      | Date range end   | datetime string    | 2018-01-02 01:05:26        |          |             |
| type          | Type of the object | string [A-Za-z0-9-] |    head-and-shoulders |          |             |
| algorithm      | Algorithm of the object | string [A-Za-z0-9-] | Korobov-1       |          |             |



### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": [
    {
      "_id": {
        "$oid": "5acfae50723f2c8540369c66"
      },
      "name": "figure1",
      "source": "binance",
      "dependsOn": "aapl",
      "dateFrom": "2017-08-11 16:50:00",
      "dateTo": "2017-08-11 17:04:00",
      "type": "ThreeLineStrike",
      "data": [
        {
          "x1": "2017-08-11 16:55:00",
          "y1": "156.91"
        },
        {
          "x1": "2017-08-11 16:58:00",
          "y1": "156.91"
        }
      ],
      "algorithm": "Krois-1"
    },
    {
      "_id": {
        "$oid": "5acfae63723f2c8540369c67"
      },
      "name": "figure2",
      "source": "binance",
      "dependsOn": "aapl",
      "dateFrom": "2017-09-12 17:46:00",
      "dateTo": "2017-09-12 18:00:00",
      "type": "ThreeLineStrike",
      "data": [
        {
          "x1": "2017-09-12 17:51:00",
          "y1": "160.7"
        },
        {
          "x1": "2017-09-12 17:54:00",
          "y1": "160.7"
        }
      ],
      "algorithm": "Krois-1"
    },
    {
      "_id": {
        "$oid": "5acfae6e723f2c8540369c68"
      },
      "name": "figure3",
      "source": "binance",
      "dependsOn": "aapl",
      "dateFrom": "2017-09-19 22:37:00",
      "dateTo": "2017-09-19 22:51:00",
      "type": "ThreeLineStrike",
      "data": [
        {
          "x1": "2017-09-19 22:42:00",
          "y1": "158.72"
        },
        {
          "x1": "2017-09-19 22:45:00",
          "y1": "158.72"
        }
      ],
      "algorithm": "Krois-1"
    }
  ],
  "message": "Objects retrieved successfully"
}
```

See description of an object attributes [here](https://github.com/aitrading/aitrading_ml/wiki/ML-Objects:-Store) 
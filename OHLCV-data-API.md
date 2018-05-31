### Get available sources
`GET /api/v1/sources/list`

#### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": [
    "binance",
    "rates"
  ],
  "message": "Sources retrieved successfully"
}
```

### Get available ticker-frequency pairs for source
`GET /api/v1/quotes/list`

### Params
| Param         | Description                        | Example                   | Required   | Default
| ------------- |------------------------------------| :------------------------:|:----------:|:-------------:|
| source        | Markets source. Default: rates. Available: rates, binance  | binance |             |    rates   |


#### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": [
    "aapl_1m",
    "googl_1m"
  ],
  "message": "Quotes retrieved successfully"
}
```


### Get OHLCV data for ticker
`GET /api/v1/rates?source=binance&ratesPair=btcusdt&dateFrom=2018-01-01%2001:05:26`

### Params
| Param         | Description                        | Example                   | Required   | Default
| ------------- |------------------------------------| :------------------------:|:----------:|:-------------:|
| source        | Markets source. Default: rates. Available: rates, binance  |   |             |               |
| ratesPair     | Markets price                      | btcusdt          |   *        |               |
| dateFrom      | Date range from                    | 2018-01-01 01:05:26       |            |               |
| dateTo        | Date range to                      | 2018-01-02 01:05:27       |            | current datetime      |
| page          | The page of the requested dataset  | 1                         |            |     1          |


#### Description

Здесь доступны курсы криптовалют `binance`, которые на текущий момент решили взять за основной источник данных для исследований.

Параметр `source` отвечает за источник данных. Сейчас у нас собрана база/источник именно `binance`, поэтому работаем только с ней. В будущем будут добавлены и другие источники и на них можно будет ссылаться при сохранении объектов.

Когда сохраняется объект, нужно указывать и источник данных. 
Cоответствующий параметр `source` добавлен в перечень атрибутов при сохранении объектов https://github.com/aitrading/aitrtading_dev/wiki/ML-Objects:-Store

То есть теперь, если найдена фигура в базе цен `binance` для криптовалютной пары, например `btgbtc`, значит при сохранении объекта необходимо указать `source=binance` и `dependsOn=btgbtc`

Текущий источник по умалчанию называется `rates`.
#### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": {
    "items": [
      {
        "open": 1.979e-05,
        "close": 1.979e-05,
        "low": 1.979e-05,
        "high": 1.979e-05,
        "date": "2018-03-29 02:00:00.000Z"
      }
    ],
    "total": 1,
    "page": 1,
    "perPage": 1000
  },
  "message": "Rates retrieved successfully"
}
```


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

### Поле data

Должно отвечать внутреннему стандарту. Наш внутренний стандарт описан по стандарту JSON Schema (http://json-schema.org/)

Поле `data` представляет из себя валидную JSON строку, удовлетворяющее правилам следующей JSON schema:

```json
{
    "title": "A set of Object's data to draw in chart",
    "type": "array",
    "additionalItems": false,
    "items": {
        "type": "object",
        "title": "Figures to draw",
        "properties": {
            "data": {
                "title": "The data of the object",
                "description": "Coordinates of the object figures to draw",
                "type": "array",
                "items": {
                    "type": "object",
                    "title": "Drawing point",
                    "anyOf": [
                        {
                            "$ref": "#/definitions/coordinates"
                        }
                    ]
                },
                "minItems": 1
            },
            "type": {
                "title": "The type of the figure to draw",
                "type": "string"
            }
        },
        "required": "data"
    },
    "minItems": 1,
    "definitions": {
        "coordinates": {
            "properties": {
                "x": {
                    "title": "The abscissa coordinate of the drawing point",
                    "type": "string",
                    "format": "date-time"
                },
                "y": {
                    "title": "The ordinate coordinate of the drawing point",
                    "type": "number"
                }
            },
            "required": [
                "x",
                "y"
            ]
        }
    }
}

```

В соответствии с этой schema пример валидных JSON data выглядит так:

```json
[
    {
        "data": [
            {
                "x": "1996-12-19T16:39:57-08:00",
                "y": 6697.06
            },
            {
                "x": "1996-12-19T16:39:57-08:00",
                "y": 6697.06
            },
            {
                "x": "1996-12-19T16:39:57-08:00",
                "y": 6694.78
            },
            {
                "x": "1996-12-19T16:39:57-08:00",
                "y": 6694.78
            }
        ],
        "type": "rectangle"
    }
]
```

Здесь выполнены следующие условия: 

* Это массив объектов. Их может быть много, но не меньше одного
* Каждый объект обязан содежрать поле `data`
* Поле `type` не обязательно. Если указано, то оно должно быть строкой
* Data - это массив объектов с точками. Точек не меньше, чем одна
* Объект "точка" обязательно содержит поле `x` и поле `y`
* Поле `x` обязательно должно быть валидной датой в формате UTC 
* Поле `y` должно быть numeric (integer, float)

### Published объекты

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


# Get OHLC Stock Data

### Request Rates Example
`GET https://ml_test.aitrading.com/api/v1/quotes?stock=adbe&dateFrom=2017-08-02%2016:37:00.000Z&dateTo=2017-08-02%2017:06:00.000Z`

### Params
| Param         | Description                        | Example                   | Required   | Default
| ------------- |------------------------------------| :------------------------:|:----------:|:-------------:|
| quote         | Quote name                         | googl                     |   *        |               |
| dateFrom      | Date range from                    | 2018-01-01 01:05:26       |            |               |
| dateTo        | Date range to                      | 2018-01-02 01:05:27       |            | current datetime      |
| page          | The page of the requested dataset  | 1                         |            |     1          |

### Available Rates Pairs
```
aal
aapl
adbe
adi
adp
adsk
algn
alxn
amat
amgn
amzn
asml
atvi
audjpy
audnzd
avgo
bidu
biib
bmrn
ca
cdns
celg
cern
chkp
chtr
cmcsa
cost
csco
csx
ctas
ctrp
ctsh
ctxs
dish
dltr
ea
ebay
esrx
expe
fast
fb
fisv
fox
foxa
gild
goog
googl
has
holx
hsic
idxx
ilmn
incy
intc
intu
isrg
jbht
jd
khc
klac
lbtya
lbtyk
lrcx
lvnta
mar
mchp
mdlz
meli
mnst
msft
mu
mxim
myl
nflx
ntes
nvda
orly
payx
pcar
pcln
pypl
qcom
qvca
regn
rost
sbux
shpg
siri
snps
stx
swks
symc
tmus
tsla
ttwo
txn
ulta
vod
vrsk
vrtx
wba
wday
wdc
wynn
xlnx
xray
```

### Response Example
**HTTP/1.1 200 OK**
`Content-Type: application/vnd.api+json`

```
{
  "success": true,
  "data": {
    "items": [
      {
        "open": "146.54",
        "date": "08-02-2017 16:50:00.000000",
        "low": "146.54",
        "high": "146.54",
        "close": "146.54"
      },
      {
        "open": "146.59",
        "date": "08-02-2017 16:51:00.000000",
        "low": "146.58",
        "high": "146.62",
        "close": "146.58"
      },
      {
        "open": "146.65",
        "date": "08-02-2017 16:52:00.000000",
        "low": "146.65",
        "high": "146.73",
        "close": "146.73"
      },
      {
        "open": "146.77",
        "date": "08-02-2017 16:53:00.000000",
        "low": "146.77",
        "high": "146.77",
        "close": "146.77"
      },
      {
        "open": "146.82",
        "date": "08-02-2017 16:54:00.000000",
        "low": "146.66",
        "high": "146.82",
        "close": "146.66"
      },
      {
        "open": "146.65",
        "date": "08-02-2017 16:55:00.000000",
        "low": "146.55",
        "high": "146.67",
        "close": "146.55"
      },
      {
        "open": "146.45",
        "date": "08-02-2017 16:56:00.000000",
        "low": "146.43",
        "high": "146.54",
        "close": "146.54"
      },
      {
        "open": "146.5",
        "date": "08-02-2017 16:57:00.000000",
        "low": "146.5",
        "high": "146.54",
        "close": "146.54"
      },
      {
        "open": "146.43",
        "date": "08-02-2017 16:58:00.000000",
        "low": "146.38",
        "high": "146.43",
        "close": "146.38"
      },
      {
        "open": "146.39",
        "date": "08-02-2017 16:59:00.000000",
        "low": "146.39",
        "high": "146.39",
        "close": "146.39"
      },
      {
        "open": "146.42",
        "date": "08-02-2017 17:00:00.000000",
        "low": "146.33",
        "high": "146.42",
        "close": "146.33"
      },
      {
        "open": "146.54",
        "date": "08-02-2017 17:01:00.000000",
        "low": "146.54",
        "high": "146.64",
        "close": "146.55"
      },
      {
        "open": "146.62",
        "date": "08-02-2017 17:02:00.000000",
        "low": "146.61",
        "high": "146.62",
        "close": "146.61"
      },
      {
        "open": "146.58",
        "date": "08-02-2017 17:03:00.000000",
        "low": "146.58",
        "high": "146.63",
        "close": "146.63"
      },
      {
        "open": "146.68",
        "date": "08-02-2017 17:04:00.000000",
        "low": "146.67",
        "high": "146.73",
        "close": "146.67"
      },
      {
        "open": "146.66",
        "date": "08-02-2017 17:05:00.000000",
        "low": "146.59",
        "high": "146.66",
        "close": "146.65"
      }
    ],
    "total": 10,
    "page": 1,
    "perPage": 1000
  },
  "message": "Stock data retrieved successfully"
}
```


# Get OHLC Stock Data

### Request Rates Example
`GET http://community.test/api/v1/quotes?stock=adbe&dateFrom=2017-08-02%2016:37:00.000Z&dateTo=2017-08-02%2017:06:00.000Z`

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
        "date": "01-01-2018 22:00:55.251000",
        "ask": "88.124",
        "bid": "87.79"
      },
      {
        "date": "01-01-2018 22:01:20.057000",
        "ask": "88.067",
        "bid": "87.865"
      },
      {
        "date": "01-01-2018 22:01:20.273000",
        "ask": "87.989",
        "bid": "87.865"
      },
      {
        "date": "01-01-2018 22:01:20.795000",
        "ask": "87.931",
        "bid": "87.865"
      },
      {
        "date": "01-01-2018 22:01:30.554000",
        "ask": "88.145",
        "bid": "87.847"
      },
      {
        "date": "01-01-2018 22:01:32.080000",
        "ask": "87.963",
        "bid": "87.865"
      },
      {
        "date": "01-01-2018 22:01:32.081000",
        "ask": "87.968",
        "bid": "87.87"
      },
      {
        "date": "01-01-2018 22:01:32.148000",
        "ask": "87.968",
        "bid": "87.871"
      },
      {
        "date": "01-01-2018 22:01:33.122000",
        "ask": "87.968",
        "bid": "87.891"
      },
      {
        "date": "01-01-2018 22:01:43.138000",
        "ask": "87.968",
        "bid": "87.892"
      },
      {
        "date": "01-01-2018 22:26:53.687000",
        "ask": "87.958",
        "bid": "87.863"
      },
      {
        "date": "01-01-2018 22:26:53.689000",
        "ask": "87.96",
        "bid": "87.872"
      }
    ],
    "total": 4299996,
    "page": 1,
    "perPage": 1000
  },
  "message": "Rates retrieved successfully"
}
```


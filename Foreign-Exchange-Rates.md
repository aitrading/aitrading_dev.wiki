### Request Rates Example
`GET /api/v1/rates?source=binance&ratesPair=btcusdt&dateFrom=2018-01-01%2001:05:26`

### Params
| Param         | Description                        | Example                   | Required   | Default
| ------------- |------------------------------------| :------------------------:|:----------:|:-------------:|
| source        | Markets source. Default: rates. Available: rates, binance  |   |             |               |
| ratesPair     | Markets price                      | btcusdt          |   *        |               |
| dateFrom      | Date range from                    | 2018-01-01 01:05:26       |            |               |
| dateTo        | Date range to                      | 2018-01-02 01:05:27       |            | current datetime      |
| page          | The page of the requested dataset  | 1                         |            |     1          |

### Available Rates for Binance
```
adabtc
adaeth
adxbnb
adxbtc
adxeth
aebnb
aebtc
aeeth
aionbnb
aionbtc
aioneth
ambbnb
ambbtc
ambeth
appcbnb
appcbtc
appceth
arkbtc
arketh
arnbtc
arneth
astbtc
asteth
batbnb
batbtc
bateth
bccbnb
bccbtc
bcceth
bccusdt
bcdbtc
bcdeth
bcptbnb
bcptbtc
bcpteth
blzbnb
blzbtc
blzeth
bnbbtc
bnbeth
bnbusdt
bntbtc
bnteth
bqxbtc
bqxeth
brdbnb
brdbtc
brdeth
btcusdt
btgbtc
btgeth
btsbnb
btsbtc
btseth
cdtbtc
cdteth
chatbtc
chateth
cmtbnb
cmtbtc
cmteth
cndbnb
cndbtc
cndeth
ctrbtc
ctreth
dashbtc
dasheth
dgdbtc
dgdeth
dltbnb
dltbtc
dlteth
dntbtc
dnteth
edobtc
edoeth
elfbtc
elfeth
engbtc
engeth
enjbtc
enjeth
eosbtc
eoseth
etcbtc
etceth
ethbtc
ethusdt
evxbtc
evxeth
fuelbtc
fueleth
funbtc
funeth
gasbtc
grsbtc
grseth
gtobnb
gtobtc
gtoeth
gvtbtc
gvteth
gxsbtc
gxseth
hsrbtc
hsreth
icnbtc
icneth
icxbnb
icxbtc
icxeth
insbtc
inseth
iostbtc
iosteth
iotabnb
iotabtc
iotaeth
kmdbtc
kmdeth
kncbtc
knceth
lendbtc
lendeth
linkbtc
linketh
lrcbtc
lrceth
lskbnb
lskbtc
lsketh
ltcbnb
ltcbtc
ltceth
ltcusdt
lunbtc
luneth
manabtc
manaeth
mcobnb
mcobtc
mcoeth
mdabtc
mdaeth
modbtc
modeth
mthbtc
mtheth
mtlbtc
mtleth
nanobnb
nanobtc
nanoeth
navbnb
navbtc
naveth
ncashbnb
ncashbtc
ncasheth
neblbnb
neblbtc
nebleth
neobnb
neobtc
neoeth
neousdt
nulsbnb
nulsbtc
nulseth
oaxbtc
oaxeth
omgbtc
omgeth
ontbnb
ontbtc
onteth
ostbnb
ostbtc
osteth
pivxbnb
pivxbtc
pivxeth
poabnb
poabtc
poaeth
poebtc
poeeth
powrbnb
powrbtc
powreth
pptbtc
ppteth
qlcbnb
qlcbtc
qlceth
qspbnb
qspbtc
qspeth
qtumbnb
qtumbtc
qtumeth
qtumusdt
rcnbnb
rcnbtc
rcneth
rdnbnb
rdnbtc
rdneth
reqbtc
reqeth
rlcbnb
rlcbtc
rlceth
rpxbnb
rpxbtc
rpxeth
saltbtc
salteth
snglsbtc
snglseth
snmbtc
snmeth
sntbtc
snteth
steembnb
steembtc
steemeth
storjbtc
storjeth
stormbnb
stormbtc
stormeth
stratbtc
strateth
subbtc
subeth
sysbnb
sysbtc
syseth
tnbbtc
tnbeth
tntbtc
tnteth
trigbnb
trigbtc
trigeth
trxbtc
trxeth
venbnb
venbtc
veneth
viabnb
viabtc
viaeth
vibbtc
vibebtc
vibeeth
vibeth
wabibnb
wabibtc
wabieth
wanbnb
wanbtc
waneth
wavesbnb
wavesbtc
waveseth
wingsbtc
wingseth
wprbtc
wpreth
wtcbnb
wtcbtc
wtceth
xembnb
xembtc
xemeth
xlmbnb
xlmbtc
xlmeth
xmrbtc
xmreth
xrpbtc
xrpeth
xvgbtc
xvgeth
xzcbnb
xzcbtc
xzceth
yoyobnb
yoyobtc
yoyoeth
zecbtc
zeceth
zilbnb
zilbtc
zileth
zrxbtc
zrxeth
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


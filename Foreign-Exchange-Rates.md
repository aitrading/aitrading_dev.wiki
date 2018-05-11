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


### Description

Здесь доступны курсы криптовалют `binance`, которые на текущий момент решили взять за основной источник данных для исследований.

Параметр `source` отвечает за источник данных. Сейчас у нас собрана база/источник именно `binance`, поэтому работаем только с ней. В будущем будут добавлены и другие источники и на них можно будет ссылаться при сохранении объектов.

Когда сохраняется объект, нужно указывать и источник данных. 
Cоответствующий параметр `source` добавлен в перечень атрибутов при сохранении объектов https://github.com/aitrading/aitrtading_dev/wiki/ML-Objects:-Store

То есть теперь, если найдена фигура в базе цен `binance` для криптовалютной пары, например `btgbtc`, значит при сохранении объекта необходимо указать `source=binance` и `dependsOn=btgbtc`

Текущий источник по умалчанию называется `rates`.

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


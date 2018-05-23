Phase 0:

![architecture_phase0](https://github.com/aitrading/aitrading_ml/blob/master/architecture/architecture_phase0.png)

## Original data Sources 
_(Binance, NYSE, etc)_

Представляют собой любые внешние источники данных, которыми мы пользуемся для наполенния собственных баз. На текущий момент основной источник - это Binance и наша база с соответствующим названием. 

## Data Tools

Сервер базы данныз (MongoDB), который служит для хранения данных по финансовым инструментом (цены, тики, бары) в формате Open High Low Close Volume (OHLCV). Например, для Binance из этой базы можно получить курсы для криптовалютной пары `btcusdt`, отправив запрос вида /api/v1/rates?ratesPair=btcusdt&source=binance&dateFrom=2018-05-22%2021:25:00.000000 , где `source=binance` - это имя базы данных с тиками криптовалютных пар, `ratesPair=btcusdt` - сама пара.

Сервер базы данных также отвечает за хранение найденных ML Объектов. 

## ML Instance

Расчётный сервер, отвечающий за поиск 
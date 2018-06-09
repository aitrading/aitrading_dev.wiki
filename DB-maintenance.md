Create db dump to archive:

`mongodump --archive=rates.20180608.gziped.archive --db rates --gzip`

Create collection dump to archive:

`mongodump --archive=rates.20180608.gziped.archive --db rates --collection aapl --gzip`

Restoring 

`mongorestore --archive=rates.20180608.gziped.archive --db rates --gzip`
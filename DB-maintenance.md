Create db dump to archive:

`mongodump --archive=rates.20180608.archive --db rates`

Create collection dump to archive:

`mongodump --archive=rates.20180608.archive --db rates --collection aapl`

Restoring 

`mongorestore --archive=rates.20180608.archive --db rates`
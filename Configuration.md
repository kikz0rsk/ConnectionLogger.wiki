Configuring CL is simple. Here will be documented options and what they do.

## Options
`secure-mode` - Will disable custom data source handling that can be set through API from another plugin  
`verbose` - Will print detailed output (for example before every cache send)

`logging`
* `player-connect` - Log player connect event  
* `player-disconnect` - Log player disconnect event

`cache`  
* `cache-size-trigger` - When cache hits this number of records, it is immediately sent to database
* `delay-before-send` - Delay before sending after first record is added to cache

`database` - Database configuration
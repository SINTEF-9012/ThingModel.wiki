## Websocket server commands

 * live
 * load :timestamp:
 * play
 * pause

## Websocket server answers

 * live
 * pause
 * :timestamp:
 * error message

## REST API

 * /
 * /create/:endpoint?name&description
 * /update/:endpoint?name&description
  * Update the name and the description
 * /:endpoint/history?precision
 * /:endpoint/infos
 * /:endpoint/clear
 * /:endoint/load/:timestamp
 * /delete/:endpoint
  * Hide the channel from the list, and it will not be loaded after the next server restart (doesn't really delete it instantly)
  * Create it again to cancel it :-)

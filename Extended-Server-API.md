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

 * /channels
 * /:endpoint/create?name&description
 * /:endpoint/update?name&description
  * Update the name and the description
 * /:endpoint?timestamp
 * /:endpoint/infos
 * /:endpoint/timeline?precision
 * /:endpoint/clear
 * /:endoint/load/:timestamp
 * /:endpoint/delete
  * Hide the channel from the list, and it will not be loaded after the next server restart (doesn't really delete it instantly)
  * Create it again to cancel:-)

## Websocket connection options

 * ?readonly=true
 * ?writeonly=true
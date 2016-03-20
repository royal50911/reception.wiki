###What is Logentries
Logentries is the logging service integrated into the Receptional web app. It will send logs from the serverside and the clientside to a central location where they can be viewed together and searched efficiently. Eventually, it should also be integrated with our mobile apps too.

###Usage
Any normal logging statement should be replaced/amended with an new logging statement using the Logentries libraries. Examples for logging on the Node.js serverside and browser javascript clientside are given below.

###Configuration
Account 
User: zizhai@ucsd.edu
Pw: **************

ClientSide
https://logentries.com/doc/javascript/
https://github.com/logentries/le_js/wiki/API
include the le.min.js file. 
init the LE with 

`<script src="/frontend/js/le.min.js"></script>`
`<script>`
`// Set up le.js`
`LE.init({token: '02da12dd-d09a-4c93-86da-ec1deb507831', page_info: 'per-entry'})`
`</script>`

Javascript side supports following log levels.
log
info
warn
error

Send log using following
`<script>`
`LE.log("a LOG level event");`
`LE.info("an INFO level event");`
`LE.warn("a WARN level event");`
`LE.error("an ERROR level event”);`
`</script>`

ServerSide
https://logentries.com/doc/nodejs/
https://github.com/logentries/le_node


Add le_node module to dependencies.
Include using following code.
`var Logger = require('le_node');`
`var log = new Logger({`
  `token:'4ed0e98c-c21f-42f0-82ee-0031f09ca161'`
`});`
Then log using following log levels.

debug
info
notice
warning
err
crit
alert
emerg

These 3 are equivalent.
`logger.notice('my msg');`
`logger.log('notice', 'my msg');`
`logger.log(2, 'my msg');`
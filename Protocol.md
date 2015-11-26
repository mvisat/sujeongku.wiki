### Login
##### Request
`"action": "login",
"nickname": "nickname"`
##### Response
`"action": "login",
"response": true|false,
"id": <id>`

### Logout
##### Request
`"action": "logout",
"id": <id>`
##### Response
`"action": "logout",
"response": true|false`

### Room List
##### Request
`"action": "roomlist"`

##### Response
`"action": "roomlist",
"response": [list of room (id, name)]`

### Create
##### Request
`"action": "create",
"name": "<name>"`

##### Response
`"action": "create",
"response": true|false`

### Join
##### Request
`"action": "join",
"id": <id>
"roomid": <roomid>`

##### Response
`"action": "join",
"response": true|false`

### Leave
##### Request
`"action": "leave",
"id": <id>`

##### Response
`"action": "leave",
"response": true|false`

### Spectate
##### Request
`"action": "spectate",
"id": <id>,
"roomid": <roomid>`

##### Response
`"action": "spectate",
"response": true|false`

### State
##### Request
`"action": "state",
"id": <id>`

##### Response
`"action": "state",
"response": [turn: <id>, board: <board>, players: [list of players], spectators: [list of spectators]]`

### Move
##### Request
`"action": "move",
"id": <id>`

##### Response
`"action": "move",
"response": true|false`
# Sujeongku Communication Protocol
Every packet that Sujeongku sends is a json-encoded string ends with a newline.

### Login
##### Request
    {
    "action": "login",
    "name": string
    }
##### Response
    "action": "login",
    "status": integer (success if > 0, already taken = 0, fail otherwise),
    "id": id
***
### Logout
##### Request
    {
    "action": "logout"
    }
##### Response
    {
    "action": "logout",
    "status": integer (success if > 0, fail otherwise)
    }
***
### Room List
##### Request
    {
    "action": "room_list"
    }
##### Response
    {
    "action": "room_list",
    "rooms": {id: (name, size, current size), ...}
    }
***
### Create
##### Request
    {
    "action": "create",
    "name": string,
    "size": integer
    }
##### Response
    {
    "action": "create",
    "status": integer (success if > 0, fail otherwise)
    }
***
### Join
##### Request
    {
    "action": "join",
    "room_id": room id
    }
##### Response
    {
    "action": "join",
    "status": integer (success if > 0, full if = 0, fail otherwise)
    }
***
### Spectate
##### Request
    {
    "action": "spectate",
    "room_id": room id
    }
##### Response
    {
    "action": "spectate",
    "status": integer (success if > 0, fail otherwise)
    }
***
### Leave
##### Request
    {
    "action": "leave",
    }
##### Response
    {
    "action": "leave",
    "status": integer (success if > 0, fail otherwise)
    }
***
### Player List
##### Request
##### Response
    {
    "action": "player_list",
    "players": [{"id": id, "name": string}, ...]
    }
***
### Spectator List
##### Request
##### Response
    {
    "action": "spectator_list",
    "spectators": [{"id": id, "name": string}, ...]
    }
***
### Game
##### Request
##### Response
    {
    "action": "game",
    "status": integer (game status invalid = -1, not started = 0, still playing = 1, draw = 2, win = 3),
    "turn": id,
    "board": matrix of id (if unoccupied < 0, id otherwise),
    "winning_rows": [row 1, row 2, ...] (if someone has win),
    "winning_columns": [column 1, column 2, ...] (if someone has win),
    }
***
### Move
##### Request
    {
    "action": "move",
    "row": 0 <= row < 20,
    "column": 0 <= column < 20
    }
##### Response
***
### Chat
##### Request
    {
    "action": "chat",
    "content": string
    }
##### Response
    {
    "action": "chat",
    "sender": {"id": id, "name": string},
    "content": string
    }
***
### Exit
##### Request
    {
    "action": "exit"
    }
##### Response
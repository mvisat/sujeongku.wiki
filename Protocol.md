# Sujeongku Communication Protocol
### Login
##### Request
    "action": "login",
    "nickname": string
##### Response
    "action": "login",
    "status": integer (success if > 0, already taken = 0, fail otherwise),
    "id": id
***
### Logout
##### Request
    "action": "logout",
    "id": id
##### Response
    "action": "logout",
    "status": integer (success if > 0, fail otherwise)
***
### Room List
##### Request
    "action": "room_list"
##### Response
    "action": "room_list",
    "rooms": [{"id": id, "name": string}, ...]
***
### Create
##### Request
    "action": "create",
    "name": string,
    "size": integer >= 3
##### Response
    "action": "create",
    "status": integer (success if > 0, fail otherwise)
***
### Join
##### Request
    "action": "join",
    "id": id,
    "room_id": room_id
##### Response
    "action": "join",
    "status": integer (success if > 0, full if = 0, fail otherwise)
***
### Spectate
##### Request
    "action": "spectate",
    "id": id,
    "room_id": room_id
##### Response
    "action": "spectate",
    "status": integer (success if > 0, fail otherwise)
***
### Leave
##### Request
    "action": "leave",
    "id": id
##### Response
    "action": "leave",
    "status": integer (success if > 0, fail otherwise)
***
### Player List
##### Request
##### Response
    "action": "player_list",
    "players": [{"id": id, "name": string}, ...]
***
### Spectator List
##### Request
##### Response
    "action": "spectator_list",
    "spectators": [{"id": id, "name": string}, ...]
***
### Game
##### Request
##### Response
    "action": "game",
    "status": integer (game is finished > 0, still playing if = 0, stopped because someone has disconnected < 0),
    "turn": id,
    "board": matrix of id (if unoccupied < 0, id otherwise)
***
### Move
##### Request
    "action": "move",
    "id": id,
    "row": 0 <= row < 20,
    "column": 0 <= column < 20
##### Response
***
### Chat
##### Request
    "action": "chat",
    "id": id,
    "content": string
##### Response
    "action": "chat",
    "sender": {"id": id, "name": string},
    "content": string
***
### Exit
##### Request
    "action": "exit",
    "id": id
##### Response
# Rest
<<swagger link here>>
Each request needs a header "authorization: Bearer <<token_here>>"

## Paths
- GET `/` - phoenix app logo
- GET `/test` - returns `{"test" => "ok"}`
- GET `/games` - 
- GET `/game/:game_id`
- POST `/display-name`, payload: `{"name" => <<name>>}`

# Phoenix Channel

## Lobby

channel name: `"lobby:_"`
returns: `socket` | `"error", {"reason" => "User not registered", "code" => 401}`

### Creating room
- message: `"create_room"` 
- payload: `{"name" => <<name>>}`
- returns: 
  - push message: `"error"`, payload: `{"reason" => <<reason>>, "name" => <<user_name>>}`
  - broadcast message: `"room_created"`, payload: `{"name" => <<user_name>>}`
### Get all rooms
- message: `"get_rooms"`, payload: ``
- returns:
  - push message: `"rooms_list"`, payload: `{"rooms" => <<rooms>>}`
### Delete a room
- message: `"delete_room"`, payload: `{"name" => <<room_name>>}`
- returns:
  - push message: `"error_when_deleting"`, `{"reason" => <<reason>>, "name" => <<room_name>>}`
  - broadcast message: `"room_deleted"`, `{"name" => <<room_name>>}`

## Room

channel name: `"room:<<room_name>>"`
returns: `socket` | `"error"`, `{"reason" => <<reason>>}`

### Getting users
- message: `"get_users"`, payload: ``
- returns: 
  - push message: `"user_list"`, payload: `{"users" => [<<user_name>>]}`

### Setting user as ready
- message: `"ready"`, payload: ``
- returns: 
  - push message: `"error"`, payload: `{"reason" => <<reason>>}`
  - broadcast message: `"ready"`, payload: `{"user_id" => <<user_id>>, "game_started" => boolean()}`

### Adding question
- message: `"add_question"`, payload: `{"question" => <<question>>}`
- returns: 
  - push message: `"error"`, payload: `{"reason" => <<reason>>}`
  - broadcast message: `"new_question"`, payload: `{"question" => <<question>>}`

### Getting questions
- message: `"get_questions"`, payload: ``
- returns: 
  - push message: `"question_list"`, payload: `{"questions" => questions}`

### Finishing the game
- message: `"get_questions"`, payload: `{"game" => [TODO]}`
- returns: 
  - push message: `"error"`, payload: `{"reason" => <<reason>>}`
  - broadcast message: `"player_finished"`, payload: `{"user_id" => <<user_id>>, "game_finished" => false}`
  - broadcast message: `"player_finished"`, payload: `{"user_id" => <<user_id>>, "game_finished" => true, "q_and_a" => TODO}`

### On termination (of connection to user)
broadcast message: `"user_left"`, payload: `{"user_id" => <<user_id>>}`


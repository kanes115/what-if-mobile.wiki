# Rest
<<swagger link here>>
# Phoenix Channel

## Lobby

channel name: "lobby:_"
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
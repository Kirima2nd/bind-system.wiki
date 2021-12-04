
## Bind_Create
> (playerid, E_BIND_TYPE:type, string:action[])

This function create the bind with `action` and `type`, 

**Returns:** `INVALID_BIND_ID` if the slot is full, otherwise will return `bind ids`.

## Bind_Execute
> (playerid, PlayerBind:slot)

This function execute the bind based on `slot` you're putting. 

**Returns:** Currently the returns is based if the slot is invalid or not.

## Bind_Delete
> (playerid, PlayerBind:slot)

This function delete the bind data based on `slot` you're putting.

**Returns:** None
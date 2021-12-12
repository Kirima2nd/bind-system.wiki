This is the example script that you can use, and each snippet have it's own usage.

## Creating bind-system with key press
```pawn
#include <a_samp>

#include <bind_system>
#include <zcmd>

// Create the variable for saving the bind ids
new PlayerBind:g_iBindIds[MAX_PLAYERS];

main() {}

// I'm going to put this bind into OnPlayerConnect
public OnPlayerConnect(playerid)
{
    // Create bind with `roleplay` action
    g_iBindIds[playerid] = Bind_Create(playerid, BIND_TYPE_COMMAND, "/me shocked after crash and die");

    // Set the keypress to KEY_CTRL_BACK (H)
    Bind_SetKeys(playerid, slot, KEY_CTRL_BACK);
    return 1;
}

// You can use this for adding another action
public Bind_OnKeyPressed(playerid, PlayerBind:slot, string:action[])
{
    if (slot == g_iBindIds[playerid])
    {
        // Do something
        printf("Player %s(%d) want to suicide", ReturnPlayerName(playerid), playerid);
    }
}

public OnPlayerDisconnect(playerid)
{
    // Clear bind data when the player disconnects
    Bind_Remove(playerid, g_iBindIds[playerid]);
    return 1;
}

// Some roleplay command or whatever
CMD:me(playerid, params[])
{
    SendClientMessage(playerid, COLOR_WHITE, ...);
}
```

For key list you can use, please refer to: https://sampwiki.blast.hk/wiki/Keys

## Creating custom action bind
```pawn
#include <a_samp>
#include <bind_system>

#include <zcmd>

// Create the variable for saving the bind ids
new PlayerBind:g_iBindIds[MAX_PLAYERS];

main() {}

// I'm going to put this bind into OnPlayerConnect
public OnPlayerConnect(playerid)
{
    // Create bind with `multiple` action
    g_iBindIds[playerid] = Bind_Create(playerid, BIND_TYPE_CUSTOM, "/me drinking a beer");
    return 1; 
}

// When the `Bind_Execute` executed, this will be called.
public Bind_OnCustomExecuted(playerid, PlayerBind:slot, const string:action[])
{
    // first we need to verify if the slot is same as we saved earlier in OnPlayerConnect
    if (slot == g_iBindIds[playerid])
    {
        // Set animation and cmd rp here
    }
    return 1;
}

public OnPlayerDisconnect(playerid)
{
    // Clear bind data when the player disconnects
    Bind_Remove(playerid, g_iBindIds[playerid]);
    return 1;
}

CMD:beer(playerid, params[])
{
    Bind_Execute(playerid, g_iBindIds[playerid]);
    return 1;
}

```
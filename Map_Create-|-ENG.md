<br></br>

```pawn
native PawnMap:Map_Create();
```
<br></br>

>Creates a new map instance.

<br></br>

Return Values:
| Type | Value | Description |
| :--- | :--- | :--- |
| `PawnMap` | `ID >= 0` | Success: Returns a unique handle for the new map. |
| `PawnMap` | `INVALID_MAP_ID (-1)` | Error: Failed to create the map. |

<br></br>
Example of creating a global map:
```pawn

/* Declare a variable to store the map identifier */
new PawnMap:MyFirstMap;

public OnGameModeInit()
{
    MyFirstMap = Map_Create();

    if (MyFirstMap == INVALID_MAP_ID)
    {
        printf("Error: Map was not created!");
    }
    else
    {
        printf("Map successfully created. ID: %d", _:MyFirstMap);
    }
    return 1;
}
```
<br></br>
Example of creating a map for a player:

```pawn

/* Declare an array to store the map identifier for players */
new PawnMap:MyFirstMapPlayers[MAX_PLAYERS];

/* OnPlayerConnect used as an example */
public OnPlayerConnect(playerid)
{
    MyFirstMapPlayers[playerid] = Map_Create();

    if (MyFirstMapPlayers[playerid] == INVALID_MAP_ID)
    {
        printf("Error: Map for player %d was not created!", playerid);
    }
    else
    {
        printf("Map successfully created for player %d. ID: %d", playerid, _:MyFirstMapPlayers[playerid]);
    }
    return 1;
}

/* Don't forget to destroy the map created for the player */
public OnPlayerDisconnect(playerid, reason)
{
    /* Check if the map exists before destroying it */
    if (Map_IsValid(MyFirstMapPlayers[playerid]))
    {
        Map_Destroy(MyFirstMapPlayers[playerid]);
        
        /* Important: reset the variable so it doesn't point to a deleted map */
        MyFirstMapPlayers[playerid] = INVALID_MAP_ID;
    }
    return true;
}
```
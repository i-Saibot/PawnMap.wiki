<br></br>

```pawn
native bool:Map_Destroy(PawnMap:mapid);
```
<br></br>

>Destroys the map instance and completely frees the memory allocated for it.

<br></br>

Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The unique identifier (handle) of the map to be deleted. |

<br></br>
Return Values:
| Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `1 (true)` | Success: The map was successfully deleted and memory was freed. |
| `bool` | `0 (false)` | Error: Invalid mapid provided (map does not exist). |

<br></br>
Example:

```pawn

/* Declare an array to store map identifiers for players */
new PawnMap:MyFirstMapPlayers[MAX_PLAYERS] = {INVALID_MAP_ID, ...};

/* OnPlayerConnect used as an example */
public OnPlayerConnect(playerid)
{
    MyFirstMapPlayers[playerid] = Map_Create();
    return 1;
}

/* Delete the map */
public OnPlayerDisconnect(playerid, reason)
{
    /* Check if the map exists before deleting */
    if (Map_IsValid(MyFirstMapPlayers[playerid]))
    {
        Map_Destroy(MyFirstMapPlayers[playerid]);
        
        /* Important: reset the variable so it doesn't point to a deleted map */
        MyFirstMapPlayers[playerid] = INVALID_MAP_ID;
    }
    return true;
}
```
<br></br>
```pawn
native PawnMap:Map_Clone(PawnMap:mapid);
```
<br></br>

>Creates a complete copy of an existing map. The new map will contain the same keys and values but will receive its own unique mapid.

<br></br>

Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map you want to copy. |

<br></br>
Return Values:
| Type | Value | Description |
| :--- | :--- | :--- |
| `PawnMap` | `ID >= 0` | Success: The handle of the new (cloned) map. |
| `PawnMap` | `INVALID_MAP_ID (-1)` | Error: Failed to clone (e.g., the original does not exist). |

<br></br>
Example:

> This is useful if you have a "template" of settings and want to issue it to each player individually.

```pawn
new PawnMap:TemplateMap;
new PawnMap:PlayerMap[MAX_PLAYERS];

public OnGameModeInit()
{
    TemplateMap = Map_Create();
    // Assuming we filled TemplateMap with default settings
    return 1;
}

public OnPlayerConnect(playerid)
{
    /* Create a personal copy from the template */
    PlayerMap[playerid] = Map_Clone(TemplateMap);

    if (Map_IsValid(PlayerMap[playerid]))
    {
        printf("Clone created for player %d", playerid);
    }
    return 1;
}
```

<br></br>
💡 Important Note:
```
Changes made to the cloned map do not affect the original.
These are two independent structures in memory.
Don't forget to delete the clone using Map_Destroy when it is no longer needed!
```
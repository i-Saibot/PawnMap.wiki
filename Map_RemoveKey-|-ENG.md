<br></br>
```pawn
native bool:Map_RemoveKey(PawnMap:mapid, key);
```

<br></br>
> Completely removes the specified key and all associated data from the map.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map. |
| `int` | `key` | The unique integer key to be removed. |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `true` | Success: The key was found and successfully removed. |
| `bool` | `false` | Error: Invalid mapid or the key does not exist in the map. |

<br></br>
Example:

```pawn
public OnGameModeInit()
{
    // Imagine a map containing active bonuses.
    // When a bonus (e.g., money boost) expires, we remove it from the map.

    new PawnMap:BonusMap = Map_Create();
    new key_bonus = 10; // Bonus ID - Money

    if (Map_RemoveKey(BonusMap, key_bonus))
    {
        printf("Bonus ID %d removed because it has expired.", key_bonus);
    }
    else
    {
        printf("Error: Bonus ID %d was not found in the active list.", key_bonus);
    }
}
```
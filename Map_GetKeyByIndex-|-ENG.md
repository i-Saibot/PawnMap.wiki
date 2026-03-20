<br></br>
```pawn
native bool:Map_GetKeyByIndex(PawnMap:mapid, index, &key);
```
<br></br>
> Allows you to retrieve a key's value by its ordinal index in the map.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map. |
| `int` | `index` | The ordinal number of the key (from 0 to Map_GetKeyCount - 1). |
| `&int` | `key` | The variable (reference) where the found key will be stored. |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `1 (true)` | Success: The key was successfully found and retrieved. |
| `bool` | `0 (false)` | Error: Index out of range or the map is empty. |

<br></br>
Example:

```pawn
public OnGameModeInit()
{
    /* This is a functional example, but it is recommended to use mapfor instead */

    new count = Map_GetKeyCount(Inventory);
    new key_value;

    for(new i = 0; i < count; i++)
    {
        if (Map_GetKeyByIndex(Inventory, i, key_value))
        {
            printf("Entry #%d has key: %d", i, key_value);
        }
    }
}
```
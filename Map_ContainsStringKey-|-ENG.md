<br></br>
```pawn
native bool:Map_ContainsStringKey(PawnMap:mapid, const key[]);
```
<br></br>
> Checks if an entry with the specified string key exists in the map.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The map identifier. |
| `string` | `key[]` | The string key to search for. |

<br></br>
Return Value:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `true` | The key was found in the map. |
| `bool` | `false` | The key does not exist or the mapid is invalid. |

<br></br>
Example:

```pawn

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Check for the key's existence before executing logic
    if (Map_ContainsStringKey(mapid, "admin"))
    {
        printf("Key 'admin' exists in this map.");
    }
    else
    {
        printf("Key 'admin' was not found.");
    }
}
```
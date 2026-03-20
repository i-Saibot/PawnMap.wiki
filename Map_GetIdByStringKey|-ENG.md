<br></br>
```pawn
native Map_GetIdByStringKey(PawnMap:mapid, const key[]);
```
<br></br>
> Finds and returns the integer identifier (ID) of an existing string key in the map.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The map identifier. |
| `string` | `key[]` | The string key whose ID needs to be retrieved. |

<br></br>
Return Value:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `int` | `id` | The unique ID of the found key. |
| `int` | `INVALID_MAP_KEY_ID` | The key was not found in the given map. |

<br></br>
Example:

```pawn

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Attempt to retrieve the key ID by its string name
    new keyid = Map_GetIdByStringKey(mapid, "Deagle");

    if (keyid != INVALID_MAP_KEY_ID)
    {
        printf("ID for key 'Deagle' found: %d", keyid);
    }
    else
    {
        printf("This string key does not exist in the map.");
    }
}
```
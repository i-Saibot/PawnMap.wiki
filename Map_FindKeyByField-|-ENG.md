<br></br>
```pawn
native Map_FindKeyByField(PawnMap:mapid, AnyTag:offset, PawnMapType:type, {Float, _}:...);
```

<br></br>
> Searches for the first key where the value of the specified field matches the target value, based on the provided data type.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMa` | `mapid` | The identifier of the map. |
| `AnyTag` | `offset` | The field offset within the structure (the field name from the enum). |
| `PawnMapType` | `type` | The data type of the field (MAP_TYPE_INT, MAP_TYPE_FLOAT, MAP_TYPE_STRING). |
| `variant` | `value` | The value to search for (supports both int and Float). |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `int` | `key` | The ID of the found key. |
| `int` | `INVALID_MAP_KEY_ID` | No matches found or an error occurred (e.g., invalid mapid). |

<br></br>
Example:
```pawn
enum item_struct
{
    Itemid,
    Float:Price,
    Name[32]
}

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Search for a key where the 'Itemid' field (integer) is set to 500
    new found_key = Map_FindKeyByField(mapid, item_struct:Itemid, MAP_TYPE_INT, 500);

    if (found_key != INVALID_MAP_KEY_ID)
    {
        printf("Item with ID 500 found at key: %d", found_key);
    }
    else
    {
        printf("Item not found.");
    }
}
```
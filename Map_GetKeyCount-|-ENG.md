<br></br>
```pawn
native Map_GetKeyCount(PawnMap:mapid);
```
<br></br>
>Returns the total number of keys currently stored in the specified container.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map to check. |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `int` | `count` | The number of active keys in the map. |

<br></br>
Example:

```pawn
public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Adding some entries
    // Map_Set(mapid, 10, data1);
    // Map_Set(mapid, 25, data2);

    printf("The map contains %d unique entries.", Map_GetKeyCount(mapid));
}
```
<br></br>
```pawn
native bool:Map_Merge(PawnMap:source_mapid, PawnMap:dest_mapid);
```
<br></br>

>Merges two maps. All data from the "source" map will be copied into the destination map. If keys overlap, the values in the destination map will be overwritten.

<br></br>

Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `dest` | Destination: the map where data is added. |
| `PawnMap` | `source` | Source: the map from which data is taken. |

<br></br>
Return Values:
| Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `1 (true)` | Success: Data successfully merged. |
| `bool` | `0 (false)` | Error: One of the map identifiers is invalid. |

<br></br>
Example:

```pawn
new PawnMap:Map1;
new PawnMap:Map2;

public OnGameModeInit()
{
    Map1 = Map_Create();
    Map2 = Map_Create();

    /* All data from Map1 will be copied into Map2 */
    Map_Merge(Map1, Map2);

    return 1;
}
```
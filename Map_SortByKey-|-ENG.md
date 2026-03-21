<br></br>
```pawn
native bool:Map_SortByKey(PawnMap:mapid, PawnMapSortOrder:order);
```
<br></br>
> Sorts all keys in the map based on the selected order.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map. |
| `PawnMapSortOrder` | `order` | Sorting order (MAP_SORT_ASC or MAP_SORT_DESC). |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `true` | Success: The map was successfully sorted. |
| `bool` | `false` | Error: Invalid mapid provided. |

<br></br>
Example:

```pawn
public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Populate the map with random keys: 10, 5, 20
    // ...

    // Sort keys in ascending order (1-2-3...)
    // MAP_SORT_ASC      // Ascending (1, 2, 3...)
    // MAP_SORT_DESC     // Descending (9, 8, 7...)

    Map_SortByKey(mapid, MAP_SORT_ASC);
    printf("Keys in the map are now ordered from smallest to largest.");
}
```
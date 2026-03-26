<br></br>
```pawn
native bool:Map_SortByField(PawnMap:mapid, offset, PawnMapSortOrder:order, PawnMapType:typeid = MAP_TYPE_INT);
```
<br></br>
> Sorts entries in the map based on the values of a specific field from an enum.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map. |
| `AnyTag` | `offset` | The field offset within the structure (the field name from the enum). |
| `PawnMapSortOrder` | `order` | Sorting order (MAP_SORT_ASC or MAP_SORT_DESC). |
| `PawnMapType` | `typeid` | Data type of the field (MAP_TYPE_INT, MAP_TYPE_FLOAT, or MAP_TYPE_STRING). |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `true` | Success: The map was successfully sorted. |
| `bool` | `false` | Error: Invalid mapid or out of bounds. |

<br></br>
> [!IMPORTANT]
> The typeid parameter defaults to MAP_TYPE_INT.
>
> If you are sorting by an integer field, you can omit this parameter.
>
> For fields containing fractional numbers (Float) or strings, specifying the type is mandatory.

<br></br>
Example:

```pawn
enum inventory_struct
{
    ItemId,     // Integer (int) -> MAP_TYPE_INT
    Price,      // Floating point (float) -> MAP_TYPE_FLOAT
    Name[32]    // String (string) -> MAP_TYPE_STRING
}

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // 1. Sorting by Item ID (INT) - type can be omitted
    Map_SortByField(mapid, inventory_struct:ItemId, MAP_SORT_ASC);

    // 2. Sorting by Price (FLOAT) - type MUST be specified
    Map_SortByField(mapid, inventory_struct:Price, MAP_SORT_DESC, MAP_TYPE_FLOAT);

    // 3. Sorting by Name (STRING) - type MUST be specified
    Map_SortByField(mapid, inventory_struct:Name, MAP_SORT_ASC, MAP_TYPE_STRING);
}
```
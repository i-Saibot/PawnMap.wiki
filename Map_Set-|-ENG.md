<br></br>
```pawn
native bool:Map_Set(PawnMap:mapid, key, const AnyTag:data_array[], size = sizeof(data_array));
```

<br></br>
>Writes a dataset (cell array) to the specified collection key. If the key already exists, all old data within it will be completely replaced by the new data.

>Upon the first call of this function for a specific map, the size of the passed array is fixed as the reference size for the entire container.

<br></br>

Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map. |
| `int` | `key` | The integer key identifier for writing data. |
| `array` | `data_array` | An array (structure) containing the set of cells to be written. |
| `int` | `size` | The size of the passed array (determined automatically). |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `true` | Success: Data successfully written (key created or updated). |
| `bool` | `false` | Error: Invalid mapid provided. |

<br></br>
> [!CAUTION]
> To work with Map_Set, you need to create an enum that will serve as the structure for the array.
>
> The name of the enum must always start with a `lowercase letter`.

<br></br>
Example:

```pawn
enum inventory_struct
{
    ItemId,
    Amount,
    Name[32],
    Note[64]
}
new PawnMap:MyFirstMapPlayers[MAX_PLAYERS];

/* OnPlayerConnect used as an example */
public OnPlayerConnect(playerid)
{
    MyFirstMapPlayers[playerid] = Map_Create();
}

stock /* Example of giving an item to a slot */
{
    new slotid = 0; // Use the key ID as the slot number

    // Item data
    new data[inventory_struct];

    data[ItemId] = 45;
    data[Amount] = 1;

    // Map_SetString is a helper function for working with strings within arrays.
    Map_SetString(data[Name], "Golden Key");
    Map_SetString(data[Note], "Opens an old door in the basement");

    if (Map_Set(MyFirstMapPlayers[playerid], slotid, data))
    {
        printf("Item '%s' successfully added to slot %d.", data[Name], slotid);
    }
    else
    {
        printf("Error: Failed to add item.");
    }
}

/* Always destroy the map on player disconnect to avoid memory leaks */
public OnPlayerDisconnect(playerid, reason)
{
    if (Map_IsValid(MyFirstMapPlayers[playerid]))
    {
        Map_Destroy(MyFirstMapPlayers[playerid]);
        MyFirstMapPlayers[playerid] = INVALID_MAP_ID;
    }
}
```
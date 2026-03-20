<br></br>
```pawn
native bool:Map_Swap(PawnMap:mapid, key1, key2);
```
<br></br>
> Swaps the data between two specified keys.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map. |
| `int` | `key1` | The first key for the exchange. |
| `int` | `key2` | The second key for the exchange. |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `1 (true)` | Success: The data was successfully swapped between keys. |
| `bool` | `0 (false)` | Error: One or both keys were not found, or the mapid is invalid. |

<br></br>
Example:
```pawn

enum inventory_struct
{
    ItemId,
    Amount
}

public OnGameModeInit()
{
    new PawnMap:Inventory = Map_Create();

    new data[inventory_struct];

    data[ItemId] = ITEM_SKIN;
    data[Amount] = 24;
    Map_Set(Inventory, 0/*slot 0*/, data);

    ///////////////

    data[ItemId] = ITEM_MONEY;
    data[Amount] = 1000;
    Map_Set(Inventory, 1/*slot 1*/, data);

    // Imagine you decided to swap these items
    new slot_a = 0; // The first selected item slot
    new slot_b = 1; // The slot to swap with

    if (Map_Swap(Inventory, slot_a, slot_b))
    {
        printf("Items successfully swapped.");
    }
    else
    {
        printf("Error: One of the slots is empty.");
    }
}
```
<br></br>

**Important:** For a successful swap, both keys must exist in the map. If you want to move an item to an empty slot, use Map_RenameKey instead.
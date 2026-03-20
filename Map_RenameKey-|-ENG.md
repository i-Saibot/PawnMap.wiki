<br></br>
```pawn
native bool:Map_RenameKey(PawnMap:mapid, old_key, new_key);
```
<br></br>
>Changes the identifier of an existing key to a new one, while fully preserving all associated data.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map. |
| `int` | `old_key` | The current key to be renamed. |
| `int` | `new_key` | The new key to be assigned to the data. |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `true` | Success: The key was successfully renamed. |
| `bool` | `false` | Error: Old key not found or the new key is already occupied. |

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

    // Imagine you have a TextDraw inventory and decided to move ITEM_SKIN to an empty slot
    new old_slot = 0;  // The slot of the selected item
    new new_slot = 12; // An empty slot where no item exists

    // Move all data from slot 0 to slot 12
    if (Map_RenameKey(Inventory, old_slot, new_slot))
    {
        printf("Data successfully moved from ID %d to ID %d", old_slot, new_slot);
    }
    else
    {
        printf("Failed to rename key (old ID not found or new ID already occupied)");
    }
}
```
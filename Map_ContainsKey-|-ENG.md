<br></br>
```pawn
native bool:Map_ContainsKey(PawnMap:mapid, key);
```

<br></br>
> Checks for the existence of the specified key in the map.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map. |
| `int` | `key` | The key to check for existence. |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `1 (true)` | Success: The key was found in the map. |
| `bool` | `0 (false)` | Error: Key does not exist or an invalid mapid was provided. |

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

    // Since we use the key as a slot index, we can check if it is occupied
    new slotid = 0; // The slot we are going to check

    if (Map_ContainsKey(Inventory, slotid))
    {
        printf("This slot is occupied.");
    }
    else
    {
        printf("This slot is empty.");
    }
}
```
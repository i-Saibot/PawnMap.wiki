<br></br>

> [!NOTE]
> Imagine we need to implement a simple inventory with a basic set of functions. In this architecture, we use the Slot ID as the unique key (Key) and the item structure as the value (Value). This allows for efficient cell management, item movement, and quick checks for bag capacity.

<br></br>
> [!NOTE]
> In this system, we use the slot ID as the Key and the item structure as the Value.

```pawn
const INVENTORY_MAX_SLOTS = 15;

enum e_inventory
{
    Item,
    Amount,
    Name[24]
}
new PawnMap:MapInventory[MAX_PLAYERS] = {INVALID_MAP_ID, ...};
new gInventoryDialogMapKey[MAX_PLAYERS][INVENTORY_MAX_SLOTS];

public OnPlayerConnect(playerid)
{
    // Create a map for each player upon connection
    MapInventory[playerid] = Map_Create();
    return 1;
}

public OnPlayerDisconnect(playerid, reason)
{
    new PawnMap:mapid = MapInventory[playerid];

    // Check for validity before destruction
    if (Map_IsValid(mapid))
    {
        // Completely destroy the map and free plugin memory
        Map_Destroy(mapid);
        
        // Reset the variable to its initial state
        MapInventory[playerid] = INVALID_MAP_ID;
    }
    return 1;
}

stock GiveInventoryItems(playerid, itemid, amount, const name[])
{
    new PawnMap:mapid = MapInventory[playerid];
    // Check if the item already exists in the inventory (by the Item field)
    new slotid = Map_FindKeyByField(mapid, e_inventory:Item, MAP_TYPE_INT, itemid);

    static data[e_inventory];

    if (slotid != INVALID_MAP_KEY_ID)
    {
        // If the item is found, increase the amount
        Map_Get(mapid, slotid, data);
        data[Amount] += amount;
        Map_Set(mapid, slotid, data);
    }
    else
    {
        // If it's a new item, check the slot limit
        if (Map_GetKeyCount(mapid) >= INVENTORY_MAX_SLOTS)
        {
            SendClientMessage(playerid, -1, "No free slots available for this item.");
            return 0;
        }

        new free_slotid = Map_GetFreeKey(mapid);
        if (free_slotid == INVALID_MAP_KEY_ID)
        {
            SendClientMessage(playerid, -1, "Error finding a free slot.");
            return 0;
        }

        data[Item] = itemid;
        data[Amount] = amount; 
        Map_SetString(data[Name], name);

        Map_Set(mapid, free_slotid, data);
    }
    SendClientMessage(playerid, -1, "Inventory updated.");
    return 1;
}

stock RemoveInventoryItems(playerid, itemid)
{
    new PawnMap:mapid = MapInventory[playerid];
    new slotid = Map_FindKeyByField(mapid, e_inventory:Item, MAP_TYPE_INT, itemid);

    if (slotid == INVALID_MAP_KEY_ID)
    {
        SendClientMessage(playerid, -1, "Error: Item not found.");
        return 0;
    }
    Map_RemoveKey(mapid, slotid);
    SendClientMessage(playerid, -1, "Item removed.");
    return 1;
}

stock UseInventoryItems(playerid, itemid, amount)
{
    new PawnMap:mapid = MapInventory[playerid];
    new slotid = Map_FindKeyByField(mapid, e_inventory:Item, MAP_TYPE_INT, itemid);

    if (slotid == INVALID_MAP_KEY_ID)
    {
        SendClientMessage(playerid, -1, "Error: Item not found.");
        return 0;
    }
    static data[e_inventory];
    Map_Get(mapid, slotid, data); 

    data[Amount] -= amount;

    if (data[Amount] <= 0)
    {
        Map_RemoveKey(mapid, slotid);
    }
    else
    {
        Map_Set(mapid, slotid, data);
    }
    return 1;
}

stock SwapInventoryItems(playerid, slot_1, slot_2) 
{
    new PawnMap:mapid = MapInventory[playerid];

    if (Map_Swap(mapid, slot_1, slot_2))
    {
        SendClientMessage(playerid, -1, "Items successfully moved.");
    }
    else
    {
        SendClientMessage(playerid, -1, "Movement error.");
    }
    return 1;
}

stock ShowInventory(playerid)
{
    new PawnMap:mapid = MapInventory[playerid];
    new string[1024];
    new index;

    mapfor(mapid, slotid)
    {
        static data[e_inventory];
        Map_Get(mapid, slotid, data);

        format(string, sizeof(string),
            "%sNo. %d\t%s\tAmount: %d\n",
            string,
            slotid,
            data[Name],
            data[Amount]
        );
        gInventoryDialogMapKey[playerid][index++] = slotid;
    }
    ShowPlayerDialog(playerid, 1000, DIALOG_STYLE_LIST, "Inventory", string, "Select", "Close");
    return 1;
}

public OnDialogResponse(playerid, dialogid, response, listitem, inputtext[])
{
    if (dialogid == 1000)
    {
        if (!response) return 0;

        new slotid = gInventoryDialogMapKey[playerid][listitem];
        new PawnMap:mapid = MapInventory[playerid];

        static data[e_inventory];
        if (Map_Get(mapid, slotid, data))
        {
            new string[144];
            format(string, sizeof(string),
                "You selected — Name: %s | ID: %d | Amount: %d",
                data[Name], data[Item], data[Amount]
            );
            SendClientMessage(playerid, -1, string);
        }
    }
    return 1;
}
```
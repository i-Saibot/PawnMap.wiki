<br></br>
```pawn
mapfor(mapid, key)
```
<br></br>
> A loop that allows you to quickly iterate through all existing keys in a map.

<br></br>
```pawn
mapfor(mapid, key)
{
    // Code that will execute for each key
}
```
<br></br>
Example:

```pawn

enum inventory_struct
{
    ItemId,
    Amount
}

// Iterate through all filled slots (keys) in the map
mapfor(PlayerInv, slotid)
{
    // For reading data, 'static' can be used instead of 'new' to optimize allocation
    static data[inventory_struct];

    Map_Get(PlayerInv, slotid, data);

    printf("Slot %d: Item ID %d, Amount: %d pcs.", slotid, data[ItemId], data[Amount]);
}
```

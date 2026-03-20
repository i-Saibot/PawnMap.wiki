<br></br>
```pawn
native Map_StringKeyToInt(PawnMap:mapid, const key[]);
```
<br></br>
> Converts a string key into its integer representation (ID) for the specified map.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The map identifier. |
| `string` | `key[]` | The string to be converted into a key ID. |

<br></br>
Return Value:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `int` | `id` | The result of the string-to-integer key conversion. |
| `int` | `INVALID_MAP_KEY_ID` | Error during conversion (empty key or invalid mapid). |

<br></br>
Example:

```pawn

enum inventory_struct
{
    Itemid,
    Amount
}

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Convert the string "Deagle" into a numeric ID
    new keyid = Map_StringKeyToInt(mapid, "Deagle");

    if (keyid != INVALID_MAP_KEY_ID)
    {
        new data[inventory_struct];

        data[Itemid] = 24;
        data[Amount] = 100;

        // Store data using the converted ID
        Map_Set(mapid, keyid, data);

        printf("String successfully converted to ID: %d", keyid);
    }
}
```
<br></br>
```pawn
native bool:Map_Get(PawnMap:mapid, key, const AnyTag:data_array[], size = sizeof(data_array));
```
<br></br>
> Retrieves the data stored under the specified key in the map and writes it into the passed array.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map. |
| `int` | `key` | The integer key identifier to read data from. |
| `array` | `data_array` | The array (structure) where the retrieved data will be stored. |
| `int` | `size` | The size of the passed array (determined automatically). |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `true` | Success: Data successfully read and written to the variables. |
| `bool` | `false` | Error: Invalid mapid or key not found. |

<br></br>
> [!CAUTION]
> The name of the enum must always start with a lowercase letter.

<br></br>

Example:

```pawn
enum weapons_struct
{
    Amount,
    Float:Strength,
    Description[21]
}

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();
    new keyid = 0; // Key for writing and reading

    // 1. Writing data
    new data[weapons_struct];

    data[Amount] = 150;
    data[Strength] = 80.0;
    // Map_SetString is a helper function for working with strings within arrays.
    Map_SetString(data[Description], "Firearm");

    Map_Set(mapid, keyid, data);

    // 2. Reading data back
    // Using 'static' is recommended for reading to allocate memory only once.
    static read_data[weapons_struct];

    if (Map_Get(mapid, keyid, read_data))
    {
        printf("ID: %d | Amount: %d | Condition: %.2f | Description: %s", 
            keyid, read_data[Amount], read_data[Strength], read_data[Description]);
    }
}
```
<br></br>
Example of how to update data within a map

```pawn
public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();
    new keyid = 0; // Key for reading and writing

    static data[weapons_struct];

    // Retrieve existing data
    Map_Get(mapid, keyid, data);

    // Increment the value
    data[Amount] += 150; 

    // Update the entry in the map
    Map_Set(mapid, keyid, data); 
}
```
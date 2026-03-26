<br></br>
```pawn
native bool:Map_SetString(dest[], const source[], max_length_source = sizeof(source));
```

<br></br>
> A helper function for safely writing a string into an array. The destination array is completely cleared before the new string is written.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `array` | `dest` | The destination array where the string will be written. |
| `string` | `source` | The source string to be written. |
| `int` | `max_length` | Maximum length (defaults to sizeof the source). |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `true` | Success: The string was successfully written. |
| `bool` | `false` | Error: Empty source or incorrect size. |

<br></br>
> [!NOTE]
> This function does not require a mapid as it works directly with arrays.
>
> It is ideal for filling string fields before saving them to a map via Map_Set.

<br></br>
Example:

```pawn
enum inventory_struct
{
    ItemId,
    Name[32]
}

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    new data[inventory_struct];
    
    // Writing the item name into the array inside the structure.
    // The function will first clear data[Name] and then write "Deagle".
    Map_SetString(data[Name], "Deagle");

    Map_Set(mapid, 1, data);
}
```
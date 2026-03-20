<br></br>
```pawn
native bool:Map_GetStringById(PawnMap:mapid, keyid, const key_str[], const size = sizeof(key_str));
```
<br></br>
> Retrieves the string name of a key by its integer identifier (ID) and writes it into an array.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The map identifier. |
| `int` | `keyid` | The numeric ID of the key whose name needs to be retrieved. |
| `string` | `key_str[]` | The array (buffer) where the string will be stored. |
| `int` | `size` | The maximum size of the buffer (defaults to sizeof). |

<br></br>
Return Value:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `true` | The string was successfully copied to key_str. |
| `bool` | `false` | Error (invalid ID or mapid). |

<br></br>
Example:

```pawn

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Assuming we obtained the key ID earlier
    new keyid = Map_GetIdByStringKey(mapid, "Deagle");

    // Now restore the key name using this ID
    new buffer[32];
    if (Map_GetStringById(mapid, keyid, buffer))
    {
        printf("Key name for ID %d is '%s'", keyid, buffer);
    }
}
```
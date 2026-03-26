<br></br>
```pawn
native bool:Map_SafeRemoveKey(PawnMap:mapid);
```

<br></br>
> Safely removes the current key from a map while inside a mapfor loop.

<br></br>
Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map. |

<br></br>
Return Values:
| Data Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `true` | Success: The key was found and successfully removed. |
| `bool` | `false` | Error: Invalid mapid or the key does not exist. |

<br></br>
> [!IMPORTANT]
> Map_SafeRemoveKey should only be used inside a mapfor loop.
>
> For removing keys in regular code, use the standard Map_RemoveKey function.

<br></br>
Example:

```pawn
public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();
    
    // Assume the map is populated (code omitted for brevity)

    mapfor(mapid, key)
    {
        // Condition to remove a specific key
        if (key == 5)
        {
            // Key ID 5 will be removed, and the iteration will continue correctly
            Map_SafeRemoveKey(mapid);
            
            // Important: After removing the current key, any code following this 
            // within the current loop iteration will not execute.
        }
    }
}
```
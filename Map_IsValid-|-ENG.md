<br></br>

```pawn
native bool:Map_IsValid(PawnMap:mapid);
```
<br></br>

> Checks whether the specified map identifier (handle) is valid and exists in memory.

<br></br>

Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The map identifier to check. |

<br></br>

Return Values:
| Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `1 (true)` | The map exists and is ready for use. |
| `bool` | `0 (false)` | The map does not exist or has been deleted. |

<br></br>

Example:
```pawn
if (Map_IsValid(MyFirstMap))
{
    /* If the map exists, destroy it */
    Map_Destroy(MyFirstMap);
}
else
{
    printf("Error: Attempted to destroy a non-existent map!");
}
```
<br></br>

> This function is useful to call before performing any actions on a map if you are unsure of its existence.
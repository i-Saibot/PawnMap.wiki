<br></br>

```pawn
native bool:Map_Clear(PawnMap:mapid);
```

<br></br>

>Completely clears the map, removing all keys and their associated values. The map itself remains valid and available for reuse.

<br></br>

Parameters:
| Data Type | Parameter | Description |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | The identifier of the map to be cleared. |

Return Values:
| Type | Value | Description |
| :--- | :--- | :--- |
| `bool` | `1 (true)` | Success: All data has been removed from the map. |
| `bool` | `0 (false)` | Error: Invalid map ID provided. |

<br></br>
Example:

> Use this function if you need to reset data (for example, at the beginning of a new round) without recreating the map from scratch.

```pawn
/* Clear the map before reuse */
if (Map_Clear(MyFirstMap))
{
    printf("Map data successfully erased. Ready for new entries.");
}
```

<br></br>

> [!NOTE]
> What is the difference between Clear and Destroy?
>
> `Map_Clear:` The map becomes empty (Map_GetKeyCount will return 0), but Map_IsValid will still return true.
>
> `Map_Destroy:` The map is completely removed from memory. Map_IsValid will return false.
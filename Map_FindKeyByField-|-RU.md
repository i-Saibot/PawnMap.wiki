<br></br>
```pawn
native Map_FindKeyByField(PawnMap:mapid, AnyTag:offset, PawnMapType:type, {Float, _}:...);
```

<br></br>
> Выполняет поиск первого ключа, в котором значение указанного поля совпадает с искомым, учитывая тип данных.

<br></br>
Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `AnyTag` | `offset` | Смещение поля в структуре (название поля из enum). |
| `PawnMapType` | `type` | Тип данных поля (MAP_TYPE_INT, MAP_TYPE_FLOAT и MAP_TYPE_STRING). |
| `variant` | `value` | Значение для поиска (поддерживает int и Float). |

<br></br>
Возвращаемое значение:
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `int` | `key` | ID найденного ключа. |
| `int` | `INVALID_MAP_KEY_ID` | Совпадений не найдено или ошибка (неверный mapid). |

<br></br>
Пример:
```pawn
enum item_struct
{
    Itemid,
    Float:Price,
    Name[32]
}

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Поиск ключа, где в поле Itemid (целое число) записано 500
    new found_key = Map_FindKeyByField(mapid, item_struct:Itemid, MAP_TYPE_INT, 500);

    if (found_key != INVALID_MAP_KEY_ID)
    {
        printf("Предмет с ID 500 найден в ключе: %d", found_key);
    }
}
```
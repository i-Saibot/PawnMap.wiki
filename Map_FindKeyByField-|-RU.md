<br></br>
```pawn
native Map_FindKeyByField(PawnMap:mapid, AnyTag:offset, {Float, _}:...);
```

<br></br>
> Выполняет поиск первого ключа, в котором значение указанного поля совпадает с искомым.

<br></br>
Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `AnyTag` | `offset` | Смещение поля в структуре (название поля из enum). |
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
    Price,
    Name[32]
}

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Поиск ключа, где в поле Itemid записано значение 500
    new found_key = Map_FindKeyByField(mapid, item_struct:Itemid, 500);

    if (found_key != INVALID_MAP_KEY_ID)
    {
        printf("Предмет с ID 500 найден в ключе: %d", found_key);
    }
    else
    {
        printf("Предмет не найден.");
    }
}
```
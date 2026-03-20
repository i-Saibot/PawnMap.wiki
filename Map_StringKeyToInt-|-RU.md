<br></br>
```pawn
native Map_StringKeyToInt(PawnMap:mapid, const key[]);
```
<br></br>
> Преобразует строковый ключ в целочисленное представление (ID) для указанной мапы.

<br></br>
Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `string` | `key[]` | Строка, которую необходимо преобразовать в ID ключа. |

<br></br>
Возвращаемое значение:
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `int` | `id` | Результат преобразования строки в числовой ключ. |
| `int` | `INVALID_MAP_KEY_ID` | Ошибка при конвертации (ключ пуст или мапа невалидна). |

<br></br>
Пример:

```pawn

enum inventory_struct
{
    Itemid,
    Amount
}

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Преобразуем строку "Deagle" в числовой ID
    new keyid = Map_StringKeyToInt(mapid, "Deagle");

    if (keyid != INVALID_MAP_KEY_ID)
    {
        new data[inventory_struct];

        data[Itemid] = 24;
        data[Amount] = 100;

        // Теперь мы можем использовать keyid вместо строки в других функциях
        Map_Set(mapid, keyid, data);

        printf("Строка успешно преобразована в ID: %d", keyid);
    }
}
```
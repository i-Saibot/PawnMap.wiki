<br></br>
```pawn
native Map_GetIdByStringKey(PawnMap:mapid, const key[]);
```
<br></br>
> Находит и возвращает целочисленный идентификатор (ID) существующего строкового ключа в мапе.

<br></br>
Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `string` | `key[]` | Строковый ключ, ID которого нужно найти. |

<br></br>
Возвращаемое значение:
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `int` | `id` | Уникальный ID найденного ключа. |
| `int` | `INVALID_MAP_KEY_ID` | Ключ не найден в данной мапе. |

<br></br>
Пример:

```pawn

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Пытаемся получить ID ключа по строке
    new keyid = Map_GetIdByStringKey(mapid, "Deagle");

    if (keyid != INVALID_MAP_KEY_ID)
    {
        printf("ID ключа 'Deagle' найден: %d", keyid);
    }
    else
    {
        printf("Такого строкового ключа не существует в мапе.");
    }
}
```
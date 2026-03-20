<br></br>
```pawn
native bool:Map_ContainsStringKey(PawnMap:mapid, const key[]);
```
<br></br>
> Проверяет, существует ли в мапе запись с указанным строковым ключом.

<br></br>
Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `string` | `key[]` | Строковый ключ для поиска. |

<br></br>
Возвращаемое значение:
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `true` | Ключ найден в мапе. |
| `bool` | `false` | Ключ отсутствует или мапа невалидна. |

<br></br>
Пример:

```pawn

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Проверяем наличие ключа перед выполнением логики
    if (Map_ContainsStringKey(mapid, "admin"))
    {
        printf("Ключ 'admin' существует в этой мапе.");
    }
    else
    {
        printf("Ключ 'admin' не найден.");
    }
}
```
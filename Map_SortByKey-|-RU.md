<br></br>
```pawn
native bool:Map_SortByKey(PawnMap:mapid, PawnMapSortOrder:order);
```
<br></br>
> Сортирует все ключи в мапе в зависимости от выбранного порядка.

<br></br>
Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `PawnMapSortOrder` | `order` | Порядок сортировки (SORT_ASC или SORT_DESC). |

<br></br>
Возвращаемое значение:
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `true` | Мапа успешно отсортирована. |
| `bool` | `false` | Ошибка (неверный mapid). |

<br></br>
Пример:

```pawn
public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Заполняем мапу ключами вразброс: 10, 5, 20
    // ...

    // Сортируем ключи по возрастанию (1-2-3...)
    // SORT_ASC = 1, // По возрастанию (1, 2, 3...)
    // SORT_DESC     // По убыванию (9, 8, 7...)

    Map_SortByKey(mapid, SORT_ASC);
    printf("Ключи в мапе теперь идут по порядку от меньшего к большему.");
}
```
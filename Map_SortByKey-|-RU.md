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
| `PawnMapSortOrder` | `order` | Порядок сортировки (MAP_SORT_ASC или MAP_SORT_DESC). |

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
    // MAP_SORT_ASC      // По возрастанию (1, 2, 3...)
    // MAP_SORT_DESC     // По убыванию (9, 8, 7...)

    Map_SortByKey(mapid, MAP_SORT_ASC);
    printf("Ключи в мапе теперь идут по порядку от меньшего к большему.");
}
```
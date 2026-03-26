<br></br>
```pawn
native bool:Map_SortByField(PawnMap:mapid, offset, PawnMapSortOrder:order, PawnMapType:typeid = MAP_TYPE_INT);
```
<br></br>
> Сортирует записи в мапе на основе значений конкретного поля из enum.

<br></br>
Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `AnyTag` | `offset` | Смещение поля в структуре (название поля из enum). |
| `PawnMapSortOrder` | `order` | Порядок сортировки (MAP_SORT_ASC или MAP_SORT_DESC). |
| `PawnMapType` | `typeid` | Тип данных в поле (MAP_TYPE_INT, MAP_TYPE_FLOAT или MAP_TYPE_STRING). |

<br></br>
Возвращаемое значение:
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `true` | Мапа успешно отсортирована. |
| `bool` | `false` | Ошибка (неверный mapid или выход за пределы массива). |

<br></br>

> [!IMPORTANT]
> Параметр typeid имеет значение по умолчанию MAP_TYPE_INT. 
> 
> Если вы сортируете по целочисленному полю, этот параметр можно не указывать. 
> 
> Для полей с дробными числами (Float) или строками указание типа обязательно.

<br></br>
Пример:

```pawn
enum inventory_struct
{
    ItemId,     // Целое число (int) MAP_TYPE_INT
    Price,      // Дробное число (float) MAP_TYPE_FLOAT
    Name[32]    // Строка (string) MAP_TYPE_STRING
}


public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // 1. Сортировка по ID предмета (INT) - тип можно не указывать
    Map_SortByField(mapid, inventory_struct:ItemId, MAP_SORT_ASC);

    // 2. Сортировка по цене (FLOAT) - тип УКАЗЫВАЕМ ОБЯЗАТЕЛЬНО
    Map_SortByField(mapid, inventory_struct:Price, MAP_SORT_DESC, MAP_TYPE_FLOAT);

    // 3. Сортировка по названию (STRING) - тип УКАЗЫВАЕМ ОБЯЗАТЕЛЬНО
    Map_SortByField(mapid, inventory_struct:Name, MAP_SORT_ASC, MAP_TYPE_STRING);
}
```
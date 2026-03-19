<br></br>
```pawn
native bool:Map_RenameKey(PawnMap:mapid, old_key, new_key);
```
<br></br>
>Изменяет идентификатор существующего ключа на новый, полностью сохраняя все связанные с ним данные.

<br></br>
**Параметры**
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `int` | `old_key` | Текущий ключ, который нужно переименовать. |
| `int` | `new_key` | Новый ключ, который будет присвоен данным. |

<br></br>
**Возвращаемое значение**
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `true` | Ключ успешно переименован. |
| `bool` | `false` | Ошибка (старый ключ не найден или новый ключ уже занят). |

<br></br>
**Пример:**
```pawn

enum inventory_struct
{
    ItemId,
    Amount
}

public OnGameModeInit()
{
	new PawnMap:Inventory = Map_Create();

    new data[inventory_struct];

    data[ItemId] = ITEM_SKIN;
    data[Amount] = 24;
	Map_Set(Inventory, 0/*slot 0*/, data);

///////////////

    data[ItemId] = ITEM_MONEY;
    data[Amount] = 1000;
	Map_Set(Inventory, 1/*slot 1*/, data);

	// Представим что у вас инвентарь на ТД и вы решили переместить предмет ITEM_SKIN в пустой слот
	new old_slot = 0; //Слот предмета который вы выбрали
	new new_slot = 12; //Это пустой слот, где нет предмета

	// Переносим все данные со слота 0 на слот 12
	if (Map_RenameKey(Inventory, old_slot, new_slot))
	{
		printf("Данные успешно перенесены с ID %d на ID %d", old_slot, new_slot);
	}
	else
	{
		printf("Не удалось переименовать ключ (возможно, старый ID не найден или новый уже занят)");
	}
}
```
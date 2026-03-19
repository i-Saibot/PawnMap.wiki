<br></br>
```pawn
native bool:Map_ContainsKey(PawnMap:mapid, key);
```

<br></br>
> Проверяет наличие указанного ключа в мапе.

<br></br>
**Параметры**
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `int` | `key` | Ключ, наличие которого нужно проверить. |

<br></br>
**Возвращаемое значение**
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `true` | Ключ найден в мапе. |
| `bool` | `false` | Ключ отсутствует или указан неверный mapid. |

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

	// Так как мы ипользуем ключ, как слот, то мы можем проверить занят ли он
	new slotid = 0; // Слот который мы будем проверять

	if (Map_ContainsKey(Inventory, slotid))
	{
		printf("Данный слот занят");
	}
	else
	{
		printf("Данный слот свободный");
	}
}
```
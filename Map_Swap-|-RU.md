<br></br>
```pawn
native bool:Map_Swap(PawnMap:mapid, key1, key2);
```
<br></br>
> Меняет местами данные двух указанных ключей.

<br></br>
**Параметры**
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `int` | `key1` | Первый ключ для обмена. |
| `int` | `key2` | Второй ключ для обмена. |

<br></br>
**Возвращаемое значение**
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `true` | Обмен данными успешно произведен. |
| `bool` | `false` | Ошибка (один или оба ключа не найдены, либо неверный mapid). |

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

	// Представим что вы решили поменять местами эти предметы

	new slot_a = 0; //Слот предмета который вы выбрали
	new slot_b = 1; //Слот предмета c который вы решили поменять местами


	if (Map_Swap(Inventory, slot_a, slot_b))
	{
		printf("Вы успешно поменяли предметы местами");
	}
	else
	{
		printf("Ошибка: Один из слотов пуст");
	}
}
```
<br></br>

**Важно:** Для успешного обмена **оба** ключа должны существовать в мапе. Если вы хотите переместить
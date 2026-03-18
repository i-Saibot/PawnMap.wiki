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
public OnGameModeInit()
{
	new PawnMap:Inventory = Map_Create();

	Map_SetValues(Inventory, 0/*slot 0*/, "dd", ITEM_SKIN, 24);
	Map_SetValues(Inventory, 1/*slot 1*/, "dd", ITEM_MONEY, 1000);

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

<br></br>
### **💡 Совет**
Всегда используйте `Map_ContainsKey` перед вызовом `Map_GetValues`, если вы не уверены на 100%, что данные существуют.
<br></br>
```pawn
native bool:Map_Set(PawnMap:mapid, key, const AnyTag:data_array[], size = sizeof(data_array));
```

<br></br>
>Записывает набор данных (массив ячеек) в указанный ключ коллекции. Если ключ уже существовал, все старые данные в нём будут полностью заменены новыми.

>При первом вызове функции для конкретной мапы, размер передаваемого массива фиксируется как эталонный для всего контейнера.

<br></br>

Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `int` | `key` | Целочисленный идентификатор ключа для записи данных. |
| `array` | `data_array` | Массив (структура), содержащий набор записываемых ячеек. |
| `int` | `size` | Размер передаваемого массива (определяется автоматически). |

<br></br>
Возвращаемое значение:
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `true` | Данные успешно записаны (ключ создан или обновлен). |
| `bool` | `false` | Ошибка (указан неверный mapid). |

<br></br>
> [!CAUTION]
> Для работы с Map_Set вам нужно создать enum, который будет служить структурой для массива.
>
> Название для enum всегда должно начинаться с `маленькой буквы`.</br>

<br></br>
Пример:

```pawn
enum inventory_struct
{
    ItemId,
    Amount,
    Name[32],
    Note[64]
}
new PawnMap:MyFirstMapPlayers[MAX_PLAYERS];

/* OnPlayerConnect взят для примера */
public OnPlayerConnect(playerid)
{
    MyFirstMapPlayers[playerid] = Map_Create();
}

stock /* Пример выдачи предмета в слот */
{
	new slotid = 0; // Используем ID ключа как номер слота

    // Данные о предмете
    new data[inventory_struct];

    data[ItemId] = 45;
	data[Amount] = 1;

    // Map_SetString — вспомогательная функция для работы со строками в массивах.
    Map_SetString(data[Name], "Золотой Ключ");
    Map_SetString(data[Note], "Открывает старую дверь в подвале");

	if (Map_Set(MyFirstMapPlayers[playerid], slotid, data))
	{
		printf("Предмет '%s' успешно добавлен в слот %d.", data[Name], slotid);
	}
	else
	{
		printf("Ошибка: Не удалось добавить предмет.");
	}
}

/* При выходе игрока обязательно удаляем мапу, чтобы избежать утечки памяти */
public OnPlayerDisconnect(playerid, reason)
{
    if (Map_IsValid(MyFirstMapPlayers[playerid]))
    {
        Map_Destroy(MyFirstMapPlayers[playerid]);
        MyFirstMapPlayers[playerid] = INVALID_MAP_ID;
    }
}
```
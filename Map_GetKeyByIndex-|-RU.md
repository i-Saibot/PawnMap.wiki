<br></br>
```pawn
native bool:Map_GetKeyByIndex(PawnMap:mapid, index, &key);
```
<br></br>
> Позволяет получить значение ключа по его порядковому индексу в мапе.

<br></br>
**Параметры**
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `int` | `index` | Порядковый номер ключа (от 0 до Map_Count - 1). |
| `&int` | `key` | Переменная (ссылка), в которую будет записан найденный ключ. |

<br></br>
*Возвращаемое значение*
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `true` | Ключ успешно найден и записан. |
| `bool` | `false` | Ошибка (индекс вне диапазона или мапа пуста). |

<br></br>
**Пример: Вывод списка всех ключей**

```pawn
public OnGameModeInit()
{
	// Это пример функции но вместо этого используйте mapfor

    new count = Map_GetKeyCount(Inventory);
    new key_value;

    for(new i = 0; i < count; i++)
    {
        if (Map_GetKeyByIndex(Inventory, i, key_value))
        {
            printf("Запись №%d имеет ключ: %d", i, key_value);
        }
    }
}
```
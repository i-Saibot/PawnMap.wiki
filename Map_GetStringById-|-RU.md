<br></br>
```pawn
native bool:Map_GetStringById(PawnMap:mapid, keyid, const key_str[], const size = sizeof(key_str));
```
<br></br>
> Получает строковое имя ключа по его числовому идентификатору (ID) и записывает его в массив.

<br></br>
Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `int` | `keyid` | Числовой ID ключа, имя которого нужно получить. |
| `string` | `key_str[]` | Массив (буфер), в который будет записана строка. |
| `int` | `size` | Максимальный размер буфера (по умолчанию sizeof). |

<br></br>
Возвращаемое значение:
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `true` | Строка успешно скопирована в key_str. |
| `bool` | `false` | Ошибка (неверный ID или мапа). |

<br></br>
Пример:

```pawn

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();

    // Допустим, мы получили ID ключа ранее
    new keyid = Map_GetIdStringKey(mapid, "Deagle");

    // Теперь восстановим имя ключа по этому ID
    new buffer[32];
    if (Map_GetStringById(mapid, keyid, buffer))
    {
        printf("Имя ключа под ID %d — '%s'", keyid, buffer);
    }
}
```
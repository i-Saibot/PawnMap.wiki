<br></br>
```pawn
native PawnMap:Map_Clone(PawnMap:mapid);
```
<br></br>

>Создает полную копию существующей мапы. Новая мапа будет содержать те же ключи и значения, но получит свой собственный уникальный mapid.

<br></br>

Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы, которую вы хотите скопировать. |

<br></br>
Возвращаемые значения:
| Тип | Значение | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `ID >= 0` | Успех: Хэндл новой (клонированной) мапы. |
| `PawnMap` | `INVALID_MAP_ID (-1)` | Ошибка: Не удалось клонировать (например, оригинал не существует). |

<br></br>
Пример использования:

> Это удобно, если у вас есть "шаблон" настроек и вы хотите выдать его каждому игроку индивидуально.

```pawn
new PawnMap:TemplateMap;
new PawnMap:PlayerMap[MAX_PLAYERS];

public OnGameModeInit()
{
    TemplateMap = Map_Create();
    // Допустим, мы заполнили TemplateMap стандартными настройками
    return 1;
}

public OnPlayerConnect(playerid)
{
    /* Создаем персональную копию из шаблона */
    PlayerMap[playerid] = Map_Clone(TemplateMap);

    if (Map_IsValid(PlayerMap[playerid]))
    {
        printf("Клон создан для игрока %d", playerid);
    }
    return 1;
}
```

<br></br>
> [!IMPORTANT]
> Это две независимые структуры в памяти.
> 
> Не забываем удалять клон через Map_Destroy, когда он больше не нужен!
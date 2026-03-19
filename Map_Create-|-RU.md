<br></br>

```pawn
native PawnMap:Map_Create();
```
<br></br>

>Создает новый экземпляр мапы.

<br></br>

Возвращаемые значения:
| Тип | Значение | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `ID >= 0` | Успех: Возвращает уникальный хэндл новой мапы. |
| `PawnMap` | `INVALID_MAP_ID` (-1) | Ошибка: Не удалось создать мапу. |

<br></br>
Пример если нам нужно создать глобальную мапу:
```pawn

/* Объявляем переменную для хранения идентификатора мапы */
new PawnMap:MyFirstMap;

public OnGameModeInit()
{
    MyFirstMap = Map_Create();

    if (MyFirstMap == INVALID_MAP_ID)
    {
        printf("Ошибка: Мапа не была создана!");
    }
    else
    {
        printf("Мапа успешно создана. ID: %d", _:MyFirstMap);
    }
    return 1;
}
```
<br></br>
Пример если нам нужно создать мапу для игрока:

```pawn

/* Объявляем массив для хранения идентификатора мапы для игрока */
new PawnMap:MyFirstMapPlayers[MAX_PLAYERS];

/* OnPlayerConnect взят для примера */
public OnPlayerConnect(playerid)
{
    MyFirstMapPlayers[playerid] = Map_Create();

    if (MyFirstMapPlayers[playerid] == INVALID_MAP_ID)
    {
        printf("Ошибка: Мапа для игрока %d не была создана!", playerid);
    }
    else
    {
        printf("Мапа успешно создана для игрока %d. ID: %d", playerid, _:MyFirstMapPlayers[playerid]);
    }
    return 1;
}

/* Также не забываем удалить мапу которую мы создали для игрока */
public OnPlayerDisconnect(playerid, reason)
{
    /* Проверяем, существует ли мапа перед удалением */
    if (Map_IsValid(MyFirstMapPlayers[playerid]))
    {
        Map_Destroy(MyFirstMapPlayers[playerid]);
        
        /* Важно: обнуляем переменную, чтобы она не указывала на удаленную мапу*/
        MyFirstMapPlayers[playerid] = INVALID_MAP_ID;
    }
    return true;
}
```
<br></br>

```pawn
native bool:Map_Destroy(PawnMap:mapid);
```
<br></br>

>Удаляет экземпляр мапы и полностью освобождает выделенную под неё память.

<br></br>

Параметры:
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Уникальный идентификатор (хэндл) мапы, которую нужно удалить. |

<br></br>
Возвращаемые значения:
| Тип | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `1 (true)` | Успех: Мапа успешно удалена и память освобождена |
| `bool` | `0 (false)` | Ошибка: Передан неверный mapid (мапа не существует) |

<br></br>
Пример:

```pawn

/* Объявляем массив для хранения идентификатора мапы для игрока */
new PawnMap:MyFirstMapPlayers[MAX_PLAYERS] = {INVALID_MAP_ID, ...};

/* OnPlayerConnect взят для примера */
public OnPlayerConnect(playerid)
{
    MyFirstMapPlayers[playerid] = Map_Create();
    return 1;
}

/* Удаляем мапу */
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